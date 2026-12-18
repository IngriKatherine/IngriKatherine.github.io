---
layout: page
title: ShopTrack on CouchDB vs. MySQL
description: Document vs. relational design for an order management system
img: assets/img/projects/card-night.jpg
importance: 2
category: data engineering
github: https://github.com/IngriKatherine/Datawarehousing_project
---

**ShopTrack** is a small online store's order system built on Apache CouchDB, a JSON document database accessed over HTTP. My team loaded the same 500 orders into CouchDB and a normalized MySQL design, ran the same tasks on both, and compared them, with MongoDB as a further point of comparison.

**My part:** update and delete operations, CouchDB revisions (MVCC) and replication, and the comparison with MySQL transactions, locking and consistency. In the live demo I showed how revisions prevent one user from silently overwriting another's change.

**Tools:** Apache CouchDB, MySQL, REST/HTTP, Mango queries.

**Code:** [Datawarehousing_project on GitHub](https://github.com/IngriKatherine/Datawarehousing_project)
