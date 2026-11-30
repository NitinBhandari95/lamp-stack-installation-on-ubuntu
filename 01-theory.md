# Part 1: What a LAMP Stack Is and Where It Is Used

This part covers the theory: what each piece of the LAMP stack does, how a request moves through it, and which kinds of applications need it. When you are ready to build one, go to [Part 2: Installing LAMP on Ubuntu 24.04](02-installation.md).

## What LAMP is

LAMP is four free pieces of software that together run a dynamic website, meaning a site that builds each page at request time from data in a database instead of serving the same fixed file to everyone.

| Letter | Software | What it does |
|---|---|---|
| L | Linux | The operating system everything else runs on |
| A | Apache | The web server. It accepts the browser's request and sends the response back |
| M | MySQL or MariaDB | The database. Users, orders, posts and passwords live here |
| P | PHP | The language the application is written in. It reads from the database and builds the HTML |

A simple way to picture it is a building. Linux is the building itself, Apache is the receptionist at the door, MySQL is the records room, and PHP is the staff member who takes your request, goes to the records room, and comes back with an answer.

A single request flows like this:

```text
Browser -> Apache -> PHP code -> MySQL (reads data) -> PHP builds the HTML -> Apache -> Browser
```

A login page is the easiest example. You enter your email and password, Apache hands them to PHP, PHP asks MySQL whether that user exists and the password matches, MySQL answers, PHP builds your dashboard, and Apache sends it back.

## Which applications need it

Anything that stores data and shows different content to different people is a good fit for LAMP:

| Type of application | Examples |
|---|---|
| Content management systems | WordPress, Joomla, Drupal |
| Online shops | WooCommerce, Magento, OpenCart |
| Login-based portals | Admin panels, HR portals, CRMs |
| Community sites | Forums, blogs with comments |
| Booking and form-based systems | Appointment booking, event registration |
| Custom PHP applications | Apps built on Laravel or CodeIgniter |
| Database tools | phpMyAdmin |

WordPress is by far the most common reason people set up a LAMP server.

## When you do not need it

A plain HTML website does not need LAMP. Apache (or nginx) just hands the files over as they are, with no PHP and no database involved, so a web server on its own is enough. Installing PHP and MySQL for a static site only adds things to patch and secure.

Applications written in other languages use other stacks. Node.js apps often use MERN (MongoDB, Express, React, Node), and Python apps commonly use Django or Flask with PostgreSQL.

---

Next: [Part 2: Installing LAMP on Ubuntu 24.04](02-installation.md)
