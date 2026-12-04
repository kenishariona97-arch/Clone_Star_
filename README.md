# Clone_Star_
NEXORA — Premium Electronics
UI Reverse Engineering Challenge | Immersive design. Native web engineering. Functional commerce.

NEXORA is an interactive electronics storefront that combines high-fidelity interface reconstruction with cinematic motion, contextual micro-interactions and client-side shopping workflows. The project demonstrates how sophisticated digital experiences can be built using native browser technologies without a frontend framework or external animation library.
Project highlights
- 3D product carousel: six categories arranged on a rotating cylindrical ring, with automatic five-second transitions, drag gestures and synchronised product information.
- Procedural galaxy: Canvas-generated stars and nebula gradients, with pointer-responsive lighting and parallax.
- Context-aware cursor: animated blue pointer that displays EXPLORE, VIEW or OPEN over the corresponding interactive cards.
- Scroll-driven Spotlight: sticky product exhibition that maps vertical scrolling to horizontal movement.
- Custom PC Builder: eight component categories, processor–motherboard socket filtering, cost aggregation and estimated power consumption.
- Functional commerce prototype: searchable catalogue, wishlist, cart, promotional pricing and simulated checkout.
Technology stack
Technology	Application
HTML5	Document structure and application containers
CSS3	Design tokens, Grid, Flexbox, responsive layouts, keyframes and 3D transforms
Vanilla JavaScript (ES6+)	Routing, state management, rendering and business logic
Canvas 2D API	Procedural galaxy graphics
SVG	Scalable icons and embedded product illustrations
DOM and Pointer Events APIs	Dynamic UI, drag gestures and contextual interactions
Web Storage API	Local persistence of cart, wishlist and demo user session
Clipboard API	Coupon copying, where supported by the browser
Google Fonts	Inter, Instrument Serif and JetBrains Mono


Getting started
No package installation, build step, API key or database is required.
1. Download or clone the project.
2. Open Nexora_Premium_Electronics3.html in a modern browser.
3. For a more reliable local development environment, open the folder in VS Code and use Live Server, or run the following command if Python is installed:
python -m http.server 8000
Open http://localhost:8000/Nexora_Premium_Electronics3.html in your browser. Internet access is needed for Google Fonts; the core application and embedded illustrations are local.
Project structure
NEXORA/
├── Nexora_Premium_Electronics3.html  # HTML, CSS, JavaScript and embedded artwork
└── README.md                       # Project documentation
The submitted implementation is a self-contained HTML file with logically separated styling, datasets, rendering functions and event handlers.
Architecture and working process
```mermaid
flowchart TD
    A[User interaction] --> B[DOM and event handlers]
    B --> C[Client-side application logic]
    C --> D[Shared state and product datasets]
    D --> E[Dynamic view rendering]
    D --> F[localStorage persistence]
    F --> D
    E --> A
```
The application follows a lightweight single-page architecture. Hash-based routing selects the active view, JavaScript renders it inside #app, and event handlers update shared state. Reusable rendering functions generate product cards, icons and product detail interfaces. Document-level event delegation handles many dynamically created controls through data-* attributes.
Application routes
Route	View
#home	Immersive storefront
#catalogue	Complete product catalogue
#catalogue-smartphones	Category-specific catalogue (also supports laptops, headphones, smartwatches, tablets and accessories)
#catalogue-new	Tagged product collection
#builder	Custom PC configuration
#offers	Promotional offers


Components and implementation
1. Adaptive navigation
The sticky header provides category navigation, search, new arrivals, PC Builder, offers, wishlist, cart and sign-in. On the homepage, the dark header state is active below 40 pixels of vertical scroll; beyond that threshold, it adopts the current theme colours through CSS transitions.
2. Procedural galaxy and 3D hero
The galaxy() function renders seeded pseudo-random stars and radial gradients using Canvas 2D. A ResizeObserver redraws the scene on size changes, and device pixel ratio is capped at 2 to control rendering workload.

The hero positions six cards at 60-degree intervals using rotateY() and translateZ(), with CSS perspective and preserved 3D transforms. heroInit2() advances the ring every 5,000 ms, supports pointer dragging and snaps to the nearest category on release. ringUI() synchronises headlines, active tabs, card emphasis and accent colours. Pointer-responsive parallax uses linear interpolation and requestAnimationFrame().
Category	Headline
Smartphones	Pocket-sized flagships
Laptops	Silicon that thinks faster
Headphones	Silence, engineered
Smartwatches	Time, re-engineered
Tablets	Canvas meets compute
Accessories	The details that matter


3. Bidirectional marquee and brand storytelling
Duplicated text sequences and CSS keyframes create continuously moving informational strips. The grey-text strip reverses the primary strip's animation direction. The Why Nexora section uses an asymmetric layout and progressively reveals individual words based on viewport-relative scroll calculations.
4. Six Aisles — Bento Grid
An asymmetric 24-column desktop CSS Grid presents six electronics departments. Custom row and column spans establish visual hierarchy, while responsive media queries reorganise cards on smaller screens. Each department links to its corresponding catalogue.
5. Context-aware custom cursor
Interaction target	Cursor state
Default	6px blue dot and 38px outlined circle
Six Aisles card	76px filled circle — EXPLORE
The Edit card	76px filled circle — VIEW
Spotlight card	76px filled circle — OPEN


The cursor uses DOM closest() detection, interpolated movement, requestAnimationFrame() and Flexbox centring. It is enabled only for devices with hover and fine-pointer capabilities. Pointer events are disabled on the cursor overlay so it does not obstruct controls.
6. The Edit and Spotlight
The Edit offers Editor’s picks, Trending and Just landed collections. Product arrays are duplicated to create a looping horizontal track that advances every five seconds. Responsive card widths determine the visible product count.

Spotlight uses a sticky full-viewport section inside a scroll wrapper. Its available horizontal distance is calculated as scrollWidth - clientWidth; vertical scroll progress is mapped to the rail's scrollLeft. Progress indicators and mouse dragging complement the exhibition.
7. Product catalogue and quick view
The initial catalogue contains 18 predefined products across six categories. Product records contain identifiers, brands, prices, ratings, review counts, specifications and demo stock data. JavaScript array filtering and sorting support category and brand selection, case-insensitive search, price ordering and rating ordering. Product cards open a quick-view modal with specifications and shopping controls.
8. Cart, wishlist and promotional pricing
The cart supports quantity changes, removal, dynamic totals and promotional codes. A JavaScript Set prevents duplicate wishlist identifiers. The cart, wishlist and demo user session are serialised to localStorage under the key nx.
Subtotal = sum(unit price × quantity)
Total    = subtotal − eligible discount + shipping
Coupon	Discount	Minimum subtotal
NEXORA10	10%	₹5,000
FLAT2000	₹2,000	₹50,000


Non-empty orders below ₹5,000 incur ₹149 shipping. Orders at or above ₹5,000 receive free shipping. Checkout is simulated locally.
9. Custom PC Builder
The configuration workflow includes processor, motherboard, memory, graphics card, cooler, power supply, case and storage.
- Filters motherboard options by processor socket identifier.
- Resets an incompatible motherboard when the processor changes.
- Aggregates component prices and estimated wattage in real time.
- Displays a PSU utilisation indicator and insufficient-capacity warning.
- Generates a custom product record when a completed build is added to the cart.
This is a rule-based configuration system, not a comprehensive hardware compatibility engine. The PSU warning is advisory rather than a checkout restriction.
10. Supporting components
Launch countdown (10 January 2027, noon IST), service assurance cards, animated partner names, selectable testimonials, newsletter form, demo sign-in, toast notifications and back-to-top navigation complete the storefront experience.
Design system and responsive behaviour
The primary accent is electric blue (#1769ff). Inter provides interface typography, Instrument Serif supplies editorial contrast, and JetBrains Mono distinguishes technical metadata. CSS custom properties centralise colours, with system dark-mode support. Responsive breakpoints at 1100px, 900px, 700px and 480px adapt card widths, grids and content layouts.

Performance-oriented techniques include transform-based animations, frame-synchronised pointer effects, passive scroll listeners, embedded SVG artwork and native browser APIs. No measured performance scores are claimed.
Customising product images
The current file includes generated SVG product illustrations and category emoji artwork. To use original reference photographs, create an img/ folder beside the HTML file, copy your images into it, and add overrides after the built-in image assignments and before the final route() call:
IMG['iphone-16-pro-max'] = 'img/iphone-16-pro-max.png';
HIMG.smartphones = 'img/smartphones.png';
IMG controls product artwork and HIMG controls hero category artwork. Department cards require separate changes to their markup to replace emoji artwork. Use the actual filenames and extensions of your images.
Suggested demonstration and validation
Test	Expected behaviour
Wait five seconds or drag the hero	Product ring advances or snaps to a category
Scroll down from the homepage top	Header changes to the active theme
Hover over interactive cards	Contextual cursor label changes
Scroll through Spotlight	Horizontal rail and progress indicators update
Search and sort the catalogue	Matching products are rendered
Add products and apply a coupon	Cart totals reflect eligible discounts
Refresh after saving a standard product	Cart and wishlist restore from browser storage
Change processor socket	Incompatible motherboard selection resets
Select a low-capacity PSU	Power warning appears
Complete all PC selections	Build can be added to the cart


These are suggested manual checks, not a completed browser test report.
Scope and future improvements
NEXORA is a frontend prototype. Product data, testimonials, stock and service claims are demonstration content. Sign-in, newsletter subscription and checkout are simulated; there is no backend, secure authentication, payment processing or live inventory integration.

Future work includes server-side validation, database-backed inventory, secure authentication, payment integration, comprehensive hardware compatibility rules, persistent custom-build records, functional mobile navigation, keyboard accessibility, reduced-motion support and automated testing. The homepage advertises 24 devices although the initial dataset contains 18; this should be reconciled before production use.
Competitive differentiation
NEXORA reverse-engineers not only the appearance of a reference interface, but also its motion, spatial composition and interaction behaviour. Its combination of procedural graphics, mathematical 3D positioning, scroll-axis mapping, contextual micro-interactions and domain-specific configuration logic demonstrates technical depth beyond a static visual replica — using native web technologies throughout.
