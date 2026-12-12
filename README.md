# Ear Candy — a retro-futuristic sound effects store

Ear Candy is a full-stack store I built for selling sound effects and beats. Instead of a standard storefront, it takes visitors on a scroll-driven journey from an old computer into a 3D world built around sound. Along the way, they can explore a virtual archive, preview audio, and purchase sounds. A private admin panel handles the work behind the store.

![The Ear Candy storefront begins at a retro computer on a dark, green-lit desk.](assets/desk.jpg)

*The Desk — where the journey begins.*

This repository is a **portfolio overview**, not the production application. It includes selected storefront screenshots, but no production source code, original audio files, or real customer data. The features below describe the full project; this repository does not currently contain a runnable demo.

## Highlights

- **An immersive storefront:** A single scroll-driven camera moves through a retro-futuristic 3D experience built with Three.js, custom shaders, and GSAP.
- **Sound as part of the interface:** Web Audio powers synthesized ambience and interaction sounds, while the visuals react to audio previews.
- **A working store:** Visitors can browse a catalog, listen to previews, and purchase sounds through Stripe Checkout.
- **A private admin area:** The owner can manage products, uploads, orders, reviews, support messages, blog posts, and settings.
- **Resumable uploads:** Large files are uploaded in chunks, so an interrupted transfer can continue instead of starting over.
- **A blog and rich editor:** A public blog pairs with an admin writing experience built with Next.js and Tiptap.
- **Designed for different devices:** Keyboard controls, reduced-motion support, a mobile layout, and a catalog fallback help make the store usable beyond the 3D experience.
- **Automated tests:** Server, browser-interface, and 3D-scene tests check different parts of the application.

## The experience

The store starts at a vintage computer. As a visitor scrolls, the camera moves through its screen into a world of sound: a waveform sea, an archive of floppy-disk products, a storm of retro pop-ups, and a room of interactive speakers. In the archive, visitors can explore shelves and open a product to learn more or listen to a preview.

A conventional catalog gives visitors another way to search, filter, and shop. If WebGL is unavailable, the catalog also provides a fallback to the 3D storefront.

### A look inside

| | |
| --- | --- |
| ![Glowing rings lead through the signal toward the archive.](assets/portal.jpg) | ![A corridor of shelves in the Ear Candy archive.](assets/archive.jpg) |
| *Through the Signal — entering the 3D world.* | *The Archive — exploring sounds on virtual shelves.* |

![Rows of green-lit speakers and a record in the sound engine.](assets/speaker-cathedral.jpg)

*The Sound Engine — an interactive room built around audio.*

## How it fits together

| Part | Role |
| --- | --- |
| Storefront | Presents the 3D experience, catalog, product previews, and checkout entry points. |
| Node.js and Express server | Connects the storefront and admin tools to products, uploads, orders, and other store data. |
| Stripe Checkout | Handles the payment step; the server processes confirmation and manages access to purchased files. |
| Admin panel | Lets the owner manage the store, including products, audio files, orders, and content. |
| Next.js editor | Provides a rich article-editing experience that connects to the Express server. |
| Tests | Exercise server behavior, interface interactions, and the 3D scene. |

For example, a visitor could discover a fictional **Night Rain** sound in the archive, listen to its preview, and choose to buy it. Stripe Checkout handles payment; the store then provides a private download link. On the other side, the owner can upload and manage the sound through the admin panel. This example is fictional and does not represent a real product or order.

## Backend highlight: Resumable uploads

Audio files and sound packs can be large, and a connection may drop before an upload finishes. To avoid sending the whole file again, Ear Candy breaks an upload into chunks and tracks its progress. If the transfer is interrupted, the owner can select the same file again and continue from where it stopped.

The full project supports uploads up to 20 GB in 64 MB chunks. It can also create short audio previews with ffmpeg when available. This keeps the original file separate from the preview a visitor hears.

## Checkout and downloads

The storefront sends a customer to Stripe Checkout to complete a purchase. The server handles checkout confirmation, including a webhook for completed payments, and provides a private, expiring download link for the purchased audio. Download limits and order management give the owner a way to help customers who need access restored.

## Admin and content

The private admin panel is where the owner manages the store rather than editing every product by hand. Its responsibilities include:

- Uploading audio and managing products, categories, artwork, and prices.
- Reviewing orders and managing download access.
- Moderating reviews and responding to support messages.
- Managing blog posts and store settings.

The full project also includes a separate Next.js and Tiptap article editor. It connects to the Express server for data; the existing admin panel continues to handle the areas that have not yet moved to the new editor.

## Tech stack

| Layer | Tools |
| --- | --- |
| Storefront | JavaScript, Three.js, GLSL, GSAP, Web Audio API |
| Backend | Node.js, Express, JSON file storage |
| Payments | Stripe Checkout and webhooks |
| Admin editor | Next.js, React, TypeScript, Tailwind CSS, Tiptap |
| Audio processing | ffmpeg for optional preview generation |
| Testing | Node.js test runner, jsdom, headless 3D tests |

## Testing

I wrote 600+ automated tests for the production project using Node.js’s built-in test runner. The suite covers key workflows like completing Stripe Checkout, enforcing download limits on purchases, and publishing blog posts. These tests help me catch regressions when I make changes.

- **Server tests** start the server in a temporary environment and exercise it over HTTP.
- **Interface tests** use jsdom to interact with the site's HTML and admin features.
- **3D tests** build the scene headlessly to check behavior without relying only on a visual walkthrough.

Together, these tests help check that the store's backend, interface, and interactive experience work as intended. The test suite is part of the private production project, not this portfolio repository.

## About this repository

I created this public repository to explain the project and the decisions behind it while keeping the production code and original audio private. It contains this overview and selected storefront screenshots; it does not include installation instructions, a link to a live demo, sample files, or a public test suite.
