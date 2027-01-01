---
layout: post
title: "Measuring Cross-Device Shopping: SQL for Ecommerce and Mcommerce Funnels"
date: 2027-01-01 00:00:00 +0000
categories: ["Analytics", "Engineering"]
tags: ["sql", "analytics", "ecommerce", "mobile commerce", "data engineering"]
description: "Practical SQL for measuring ecommerce and mcommerce together: an event schema, funnels by device, cross-device buyers and the mix-shift trap."
image: "https://cdn.sanity.io/images/563mnkns/production/224b08741f3a43452e0d496dbe1749c21c9d7f59-1200x799.jpg"
author: "TechCirkle Editorial Team"
---

Most reports split ecommerce from mcommerce by the device that placed the order. This is easy to compute and it answers the wrong question. Someone who researches on a phone and pays on a laptop shows up as a mobile failure and a desktop success.

![Couple on a sofa shopping online with a laptop and a mobile phone](https://cdn.sanity.io/images/563mnkns/production/224b08741f3a43452e0d496dbe1749c21c9d7f59-1200x799.jpg)

This note gives a small event schema and four queries to measure the channels properly. The SQL is PostgreSQL. It should need only minor changes elsewhere.

Terms first: ecommerce is all online buying, and mcommerce is the subset on phones and tablets. In the schema it is one column.

## The schema

```sql
CREATE TABLE shop_event (
  event_id     uuid PRIMARY KEY,
  occurred_at  timestamptz NOT NULL,
  name         text NOT NULL,   -- product_view, add_to_basket, checkout_start, order_paid
  client       text NOT NULL,   -- mobile_web, desktop_web, app
  session_id   text NOT NULL,
  customer_id  uuid,            -- null until known, and only with consent
  product_id   text,
  order_id     uuid,
  entry_source text             -- search, ad, email, ai_assistant, direct
);
```

Three rules keep this usable:

1. Each event name has one definition that applies to all clients. Write down the exact moment it fires.
2. `event_id` is created on the client, so that retries on weak connections can be removed.
3. `order_paid` comes from the server, after the payment provider confirms it. Clients lose the connection too often to be trusted here.

## Query 1: a funnel for each client

```sql
WITH s AS (
  SELECT session_id, client,
         bool_or(name = 'product_view')   AS viewed,
         bool_or(name = 'add_to_basket')  AS added,
         bool_or(name = 'checkout_start') AS started,
         bool_or(name = 'order_paid')     AS paid
  FROM shop_event
  WHERE occurred_at >= now() - interval '30 days'
  GROUP BY session_id, client
)
SELECT client,
       count(*) FILTER (WHERE viewed)  AS viewed,
       count(*) FILTER (WHERE added)   AS added,
       count(*) FILTER (WHERE started) AS started,
       count(*) FILTER (WHERE paid)    AS paid,
       round(100.0 * count(*) FILTER (WHERE paid)
             / nullif(count(*), 0), 2) AS conversion_pct
FROM s
GROUP BY client;
```

Look for the step where the mobile funnel drops more than the desktop one. That step is your project. If the two are parallel until payment, the form is the suspect.

For the server-side `order_paid` event, pass the session and client from the checkout request. If you don't, every mobile session looks unpaid.

## Query 2: buyers who used more than one device

```sql
WITH orders AS (
  SELECT order_id, customer_id, client AS paid_on, occurred_at
  FROM shop_event
  WHERE name = 'order_paid' AND customer_id IS NOT NULL
),
touch AS (
  SELECT o.order_id, o.paid_on,
         bool_or(e.client <> o.paid_on) AS used_other
  FROM orders o
  JOIN shop_event e
    ON e.customer_id = o.customer_id
   AND e.occurred_at BETWEEN o.occurred_at - interval '14 days'
                         AND o.occurred_at
  GROUP BY o.order_id, o.paid_on
)
SELECT paid_on, count(*) AS orders,
       round(100.0 * avg(used_other::int), 1) AS cross_device_pct
FROM touch
GROUP BY paid_on;
```

This gives a lower bound. You only see devices on which the person signed in. State that in the report, and do not fill the gap with fingerprinting. It is unreliable, and in many places it needs consent that you do not have.

![Customer paying with a smartphone at a cafe counter](https://cdn.sanity.io/images/563mnkns/production/4da267a4d968812c652d3e8265b9e787ec79be85-1200x800.jpg)

## Query 3: mix shift against real change

A blended conversion rate moves when the device mix moves. Separate the two effects before anybody reacts.

```sql
-- m(client, visits_a, orders_a, visits_b, orders_b): two periods
WITH t AS (
  SELECT *,
         visits_a::numeric / sum(visits_a) OVER () AS share_a,
         visits_b::numeric / sum(visits_b) OVER () AS share_b,
         orders_a::numeric / visits_a AS rate_a,
         orders_b::numeric / visits_b AS rate_b
  FROM m
)
SELECT sum((share_b - share_a) * rate_a) AS mix_effect,
       sum(share_b * (rate_b - rate_a))  AS rate_effect
FROM t;
```

The two parts add up to the total change. Take 70,000 mobile visits at 2% and 30,000 desktop visits at 3.4%. Add 20,000 mobile visits at the same rate. The blended figure falls from 2.42% to 2.35%. The rate effect is zero, so the whole fall is mix. Nobody broke anything.

## Query 4: visitors from AI assistants

AI tools are a growing source of retail visits, and these visitors often land straight on a product page. Track them as an entry source, and compare by client.

```sql
SELECT client, entry_source,
       count(DISTINCT session_id) AS sessions,
       count(DISTINCT session_id) FILTER (WHERE name = 'order_paid') AS paid
FROM shop_event
WHERE entry_source IN ('ai_assistant', 'search')
GROUP BY client, entry_source;
```

Classify by referrer where there is one, and expect an undercount, as some assistant apps open links without it. Treat small numbers with care. Ten orders are an anecdote.

## Before you trust any of it

- Filter bots and your own staff.
- Check that paid events match the order table for the same day.
- Compare one day of `checkout_start` on each client by hand, screen by screen.
- Record the app version, since a broken release looks just like a change in behaviour.

App users need a further warning. They chose to install, so they are your keenest customers. Their conversion rate says little about what an app would do for everyone else.

The wider discussion, with benchmarks and advice on apps and budgets, is in [the difference between ecommerce and mcommerce](https://techcirkle.com/blog/difference-between-ecommerce-and-mcommerce). If your numbers don't agree with each other, [ask us to look](https://techcirkle.com/contact-us).

## Frequently Asked Questions

### How do I track a customer across devices?
Through sign-in, with consent. Give people a reason to sign in, such as a saved basket, and report the result as a lower bound.

### What is mix shift?
A change in an average caused by a change in the proportions of the groups, and not by any change within a group.

### Should tablets count as mobile?
Most definitions of mcommerce include them. Keep the raw device type so that you can separate them if behaviour differs.

### Why should the paid event come from the server?
Mobile clients often lose connection after payment. The server and the payment provider know the true result.

### How long should the cross-device window be?
Start with 14 days and adjust it to your buying cycle. Expensive products need longer.
