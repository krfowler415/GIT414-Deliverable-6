GIT 414 – Deliverable 6 - Discoverability and Structured Content Package - Metadata Report

Kevin Fowler


# Project Scope:

The discoverability updates focused on the three currently implemented pages of my capstone, Desert After Dark. I built upon the semantic structure, descriptive accessible names, and image alternatives from Deliverable 5 while keeping the existing design and card interactions.

Published website: https://krfowler415.github.io/GIT414-Deliverable-6/


# Metadata Inventory:

**Home**

- Page purpose: Introduce the website and three featured nocturnal animals.
- Primary user task: Discover the site and explore the featured animals.
- Title: Sonoran Wildlife at Night | Desert After Dark
- Meta description: Discover nocturnal wildlife in the Sonoran Desert, including the Arizona bark scorpion, elf owl, and ringtail.
- H1: Sonoran Wildlife at Night
- Canonical: https://krfowler415.github.io/GIT414-Deliverable-6/index.html (self-referencing)

**Nocturnal Natives**

- Page purpose: Present 15 nocturnal animal profiles.
- Primary user task: Select an animal and learn about its habitat, behavior, and fun fact.
- Title: Nocturnal Natives | Desert After Dark
- Meta description: Meet 15 nocturnal animals of the Sonoran Desert and explore their habitats, behaviors, and interesting facts.
- H1: Nocturnal Natives
- Canonical: https://krfowler415.github.io/GIT414-Deliverable-6/nocturnal-natives.html (self-referencing)

**Adaptations**

- Page purpose: Explain six ways wildlife survives after dark.
- Primary user task: Explore adaptations such as shelter, camouflage, and echolocation.
- Title: Adaptations | Desert After Dark
- Meta description: Explore how Sonoran Desert wildlife uses shelter, camouflage, and other traits and behaviors to survive.
- H1: Adaptations
- Canonical: https://krfowler415.github.io/GIT414-Deliverable-6/adaptations.html (self-referencing)

Challenges, Exploring the Night, and About are still planned. Their metadata will be finalized once their content is developed.


# Titles, Headings, and Internal Links:

I updated the Home page title and all three meta descriptions to more accurately reflect the visible content. Each page has a unique title and description. I kept the existing H1 headings and the section and card headings established in Deliverable 5.

- Home: The Explore Animals link leads to `nocturnal-natives.html`, and the three featured animal links lead to their individual profiles using URL fragments. The original “More” links have descriptive accessible names and nearby animal headings.
- Nocturnal Natives and Adaptations: Both pages link back to Home and to each other through the main navigation.
- I removed the placeholder `href="#"` attributes from the three unfinished navigation items while keeping their labels visible. Links to implemented pages retain their actual destinations and can be crawled without JavaScript.


# Canonical, Robots, and Sitemap Decisions:

- Canonical: Applies now. Each published page has a self-referencing canonical identifying its preferred Deliverable 6 URL. This is a preference rather than a guarantee that a search engine will select that URL ([Google canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)).
- Robots: No project-specific robots restrictions are needed right now since the implemented pages are intended to be publicly accessible. I did not add a restrictive robots meta tag or create a robots.txt file. Host-level robots rules have not been verified.
- Sitemap: Deferred until the remaining pages are built. The current site is small and its three pages are connected through navigation. Google's [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) explains why a sitemap may not be necessary for a small, internally linked site.


# Social Metadata and Structured Data:

I added Open Graph metadata to the Home page using the following values:

- Title: Sonoran Wildlife at Night | Desert After Dark
- Description: Discover nocturnal wildlife in the Sonoran Desert, including the Arizona bark scorpion, elf owl, and ringtail.
- URL: https://krfowler415.github.io/GIT414-Deliverable-6/index.html
- Type: `website`
- Image: https://krfowler415.github.io/GIT414-Deliverable-6/images/sonoran-desert-twilight.webp

I also added a Schema.org `WebPage` JSON-LD item using the same title, description, and URL. This type reflects the Home page as an introduction to the website and doesn't make claims about content that isn't present. Both sets of metadata appear in the `<head>` of `index.html`.


# Image Discoverability:

The animal and adaptation images use descriptive filenames, responsive JPG/WebP versions, alternative text, and nearby headings and descriptions. I retained these features from Deliverable 5 and corrected the Yucca Moth image references to use the same 320, 640, and 960 pixel widths as most other animal images. The larger Yucca Moth versions were upscaled from the 320-pixel source.

The following are examples of important images from the three pages:

| Page / Image | Alt text | Nearby content / relevance | HTML width × height |
|---|---|---|---|
| Home / Nocturnal Natives: `arizona-bark-scorpion-640.jpg` | Arizona bark scorpion on a paved surface. | Scorpion profile and nighttime activity | 2048 × 1266 |
| Home / Nocturnal Natives: `elf-owl-640.jpg` | Elf owl perched on a tree trunk. | Owl profile and nighttime hunting | 2048 × 1327 |
| Home / Nocturnal Natives: `ringtail-640.jpg` | Ringtail standing on rocks at night. | Ringtail profile and climbing behavior | 750 × 500 |
| Nocturnal Natives: `kit-fox-640.jpg` | Three kit foxes peering out of a drainage culvert. | Kit Fox profile and den habitat | 942 × 748 |
| Nocturnal Natives: `yucca-moth-640.jpg` | Yucca moth placing pollen onto a yucca flower. | Yucca Moth profile and pollination fact | 640 × 630 |
| Adaptations: `saguaro-shelter-640.jpg` | Silhouetted saguaro cacti at sunset in the Sonoran Desert. | Shelter Among Saguaros; cactus nesting sites | 960 × 640 |
| Adaptations: `hidden-in-plain-sight-640.jpg` | Camouflaged lizard blending into the textured bark of a tree. | Hidden in Plain Sight; camouflage | 960 × 640 |
| Adaptations: `echolocation-640.jpg` | Photograph of a bat and moth with illustrated outgoing sonar waves and returning echoes. | Listening in the Dark; how bats use sound | 960 × 522 |

The dimensions listed are the declared HTML width and height attributes, not measurements of every individual responsive file. The Home hero uses `sonoran-desert-twilight.webp` and an ultrawide version as decorative CSS backgrounds, so there is no HTML alt attribute. The nearby heading and introduction provide context. Descriptive filenames, alternatives, and relevant surrounding content follow [Google's image guidance](https://developers.google.com/search/docs/appearance/google-images).


# Validation and Testing:

I ran the W3C Nu HTML Checker on all three published pages and tested the Home page's JSON-LD snippet using the Schema.org Markup Validator.

| Page / Test | Errors | Warnings |
|---|---|---|
| Home – HTML | 0 | 0 |
| Nocturnal Natives – HTML | 0 | 0 |
| Adaptations – HTML | 0 | 0 |
| Home – JSON-LD (one WebPage item) | 0 | 0 |

- Source inspection: Reviewed titles, descriptions, headings, canonical URLs, links, and image attributes in the HTML. I also inspected the published Home page source and confirmed its five Open Graph tags, canonical link, and JSON-LD.
- Open Graph: Opened the image URL directly and confirmed it loads. Actual previews on social media platforms have not been tested.
- Browser testing: Checked all three pages, navigation, featured animal links, images, card interactions, and mobile layouts. Everything worked as intended. The echolocation image appears slightly smaller than the other adaptation images, but I left it as is for now. Individual responsive image variants have not all been tested separately.

Validation screenshots are included in the `evidence/` folder.


# Ranking-Claim Limits:

Adding metadata can help search engines better understand the content, but that doesn't necessarily mean the pages will rank any higher. I haven't measured search rankings, indexing, or traffic.

The same goes for structured data. Passing the Schema.org validation check doesn't mean the page will receive rich results, as explained in [Google's structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).

Adding Open Graph metadata also doesn't guarantee that the preview will always look the way I want it to since different platforms may handle that information differently.

Overall, these updates help prepare the website for its final release without changing the design or functionality established in the previous deliverable.


# Additional References:

- [Google Search Central – Crawlable links](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)
- [Google Search Central – Robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [The Open Graph protocol](https://ogp.me/)
- [Schema.org – WebPage](https://schema.org/WebPage)
