---
title: '[IT] SQL Games'
description: 'A web game for learning SQL through story-based scenarios, my bachelor project, now used in teaching at TUL.'
pubDate: 'Dec 01 2026'
heroImage: '../../assets/projects/sqlgames/sqlcraft.png'
---

SQL Games is my bachelor's project, which I built together with a classmate. It's a web game where you learn SQL by solving story-based scenarios. You might be crafting a diamond sword in a blocky world, or fixing your thesis so you can escape the university's information system, and every step is a SQL query.

Everything runs right in the browser (React + SQL.js), so there's nothing to install. Each new game is just a JSON file, and a GitHub Actions pipeline checks it automatically before it goes live. My part was mostly the algorithm that decides whether a query is correct (you can rename or reorder columns and still pass), plus organising the user testing.

Since 06/2026 it's been used in teaching at TUL, we showed it at Noc vědců, and I got an extraordinary scholarship for handing it over to the university. My own scenario in it is called SQLcraft (that's the one in the picture at the top).

![The game library with SQL Craft and Escape from TUL](../../assets/projects/sqlgames/library.png)

You can try it right [here](https://sqlgames.fm.tul.cz/)
