# Transport Lubiński — bilingual passenger transport website

[Polski](README.pl.md)

A commercial website for a passenger transport company based in Sztum, Poland. Visitors can explore services in Poland and across Europe, find a suitable vehicle, and send a travel enquiry.

**[Visit the live site](https://transportlubinski.pl/)** · [English site](https://transportlubinski.pl/en/)

![Transport Lubiński homepage with the language switcher and links to the fleet and enquiry form](docs/screenshots/strona-glowna.png)

## Project scope

This was a solo project, from defining the requirements with the client to launching the website on its production domain. The work included designing and building the site in Polish and English, creating the fleet catalog and American School Bus page, implementing the PHP contact form, and selecting and configuring hosting for the Next.js static export and the form.

## Main features

- **Fleet catalog** groups vehicles into minibuses and coaches. Vehicle pages show capacity and equipment to help visitors choose a vehicle for their group.
- **American School Bus** has a dedicated rental page with a vehicle gallery.
- **Polish and English versions** use separate URLs and a language switcher.
- **Contact form** collects enquiries about routes, dates, and trip details. The PHP backend validates submissions and sends them by email.

![Minibus fleet page showing the Mercedes Sprinter, passenger capacity, and equipment](docs/screenshots/katalog-floty.png)

![Travel enquiry form alongside business contact details and a map](docs/screenshots/formularz-kontaktowy.png)

## Technology

The frontend uses Next.js and React and is deployed as a static export. Fleet photos are served as WebP files in several sizes. PHP handles the contact form and PHPMailer sends email through SMTP.

## Explore the live site

- [Fleet catalog](https://transportlubinski.pl/nasza-flota/)
- [American School Bus and gallery](https://transportlubinski.pl/american-school-bus/)
- [Contact form](https://transportlubinski.pl/kontakt/)
