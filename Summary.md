# Summary

The website is comprised of multiple "container", each responsible for different tasks. The containers can communicate to each other, but only a few of them are permitted to communicate to the greater internet.

## Phylactery

This is the main container, responsible for running the website itself. The website is built out of Django, a Python-based web framework designed for working with databases.

## Lich

Lich is the Unigames discord bot, made in Python. It communicates with Discord via [discord.py](https://discordpy.readthedocs.io/en/stable/), a Python module that acts as an intermediary to the Discord API.

It's also worth noting that Lich is run entirely asynchronously. Care must be taken to not block the execution of the program.

## Celery-Beat and Celery-Worker

Celery is a fancy task-queue, which allows the website to schedule tasks for later (usually impossible, since all Django does normally is respond to web requests.) Celery uses two containers to get the job done. Celery-Beat is responsible for running tasks at specific times (every night at midnight, for example), while Celery-Worker is responsible for actually executing the tasks.

The primary job that Celery is used for is sending emails, but it also does other tasks like updating user permissions and checking for overdue library items.

## Telepathy

Telepathy is a websocket server, designed for communicating with a LED display board in Unigames.

## Postgres

Postgres (short for PostgreSQL) is the database that stores all of the fluctuating information used by Phylactery. Through Django, it stores all membership information, library items, news, borrowings, and everything in between.

## Redis

Redis is the internal intermediary between all of the other containers. It acts as a very fast key=value storage system, that any connected container can set, get, and watch for updates. It is used by Celery to schedule tasks, and by Phylactery, Lich, and Telepathy to handle the door system. 

