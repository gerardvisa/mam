# MAM: My Accounting Manager

## Introduction

MAM aims to become your personal expense tracker and finance assistant. The main features it provides are:
- Transaction registering for both expenses and incomes
- Category management for tagging your transactions and obtaining more fine-grained stats later
- Budgeting for month and year periods
- Stats dashboard for pre-defined or customized time intervals

It was born from the need of the project creators to have a standarized way of tracking expenses, budgeting and getting meaningful stats from it. They both used Google Sheets for that purpose, and the documents were getting a bit too complex to maintain.
Additionally, a project of this characteristics is ideal to put in practice knowledge of programming and project management.

## Technical notes

This is the backend part of MAM, containing the business logic and REST API written in Python with Django as a framework. It also has configured a MySQL database to store the data.
Altogether, the application runs with Docker containers already orchested in a docker-compose file, providing a fast backend service and allowing flexibility to integrate with a frontend side.
