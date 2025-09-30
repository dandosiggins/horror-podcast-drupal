\# Horror Podcast Drupal Site



A custom Drupal 10 website built as a learning project to explore content management, theming, and web development concepts through creating a platform for a horror-focused podcast.



\## Project Overview



This project served as hands-on experience with Drupal's architecture, custom content modeling, and theme customization. The site features a dark, horror-themed aesthetic designed to complement podcast content about horror films and cultural phenomena.



\## Technologies Used



\- \*\*Drupal 10\*\* - Content management system

\- \*\*DDEV\*\* - Local development environment

\- \*\*Claro Theme\*\* - Base theme (chosen after evaluating Olivero and Stark)

\- \*\*Asset Injector Module\*\* - For custom CSS implementation

\- \*\*Drush\*\* - Command-line administration tool

\- \*\*Composer\*\* - PHP dependency management



\## Features Implemented



\### Custom Content Architecture

\- \*\*Podcast Episode Content Type\*\* with custom fields:

&nbsp; - Episode Number

&nbsp; - Episode Date

&nbsp; - Audio File upload

&nbsp; - Episode Duration

&nbsp; - Horror Movies Discussed

&nbsp; - Guest Information

&nbsp; - Body/Show Notes



\### Views \& Display

\- Episodes listing page with sortable table display

\- Custom episode detail pages

\- Hover effects and visual feedback



\### Navigation \& Structure

\- Custom main menu with proper active states

\- Dedicated homepage separate from episode archive

\- About page



\### Theming \& Design

\- Dark color scheme (#1a1a1a background, #8B0000 accent red)

\- Custom CSS targeting Claro theme structure

\- Responsive table styling with hover effects

\- Form styling for search and inputs

\- Typography hierarchy using Georgia serif font



\## Technical Learning Outcomes



\### Content Modeling

\- Created custom content types with multiple field types

\- Configured field display and form settings

\- Understood node structure and content entities



\### Views

\- Built custom content listings

\- Configured table displays

\- Implemented sorting and filtering



\### Theming Challenges

\- Evaluated multiple base themes (Olivero, Stark, Claro)

\- Learned to inspect and override theme CSS

\- Dealt with CSS specificity and !important declarations

\- Debugged layout issues across different theme structures



\### Module Management

\- Installed modules via Composer

\- Configured Asset Injector for CSS injection

\- Used Drush for cache clearing and administration



\### Development Workflow

\- Set up local development with DDEV and Docker

\- Used command-line tools for site management

\- Implemented version control best practices



\## Key Challenges Solved



1\. \*\*Theme Evaluation\*\* - Tested three different base themes to find the right balance between minimal structure and functional layout

2\. \*\*CSS Specificity\*\* - Overcame complex existing styles (particularly Olivero's gradient backgrounds using CSS variables)

3\. \*\*Navigation Active States\*\* - Resolved duplicate active menu items when homepage and episodes page conflicted

4\. \*\*Layout Debugging\*\* - Fixed Stark theme's title positioning bug by switching themes

5\. \*\*Visual Polish\*\* - Achieved consistent hover states and color schemes across all components



\## Installation Notes



This project requires:

\- PHP 8.1+

\- MySQL/MariaDB

\- Composer

\- DDEV (or similar local development environment)



Configuration exports are included for recreating the content types and views structure.



\## Lessons Learned



\- Choosing the right base theme matters significantly for development efficiency

\- CSS debugging requires understanding both browser developer tools and theme structure

\- Drupal's architecture separates content from presentation effectively

\- Starting with minimal styling and building up is often easier than fighting complex existing styles

\- Clear cache frequently when developing (ddev drush cr became second nature)



\## Future Enhancements



Potential additions if continued:

\- Taxonomy for horror subgenres (slasher, supernatural, body horror, etc.)

\- Advanced Views with genre filtering

\- Audio player integration

\- User comments and ratings

\- RSS feed for podcast directories

\- Mobile-responsive hamburger menu



---



\*This project was built as a learning exercise to understand Drupal's content management capabilities and develop practical web development skills.\*

# horror-podcast-drupal
