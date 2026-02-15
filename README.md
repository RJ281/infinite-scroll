# Infinite Scroll

An interactive web application that displays random photos from the Unsplash API with infinite scroll functionality. As you scroll down the page, more images are automatically loaded and displayed.

## Features

- **Infinite Scroll**: Automatically loads new images as you scroll near the bottom of the page
- **Unsplash API Integration**: Fetches high-quality random photos from Unsplash
- **Dynamic Loading**: Shows a loader animation while images are being fetched
- **Responsive Design**: Works seamlessly across different screen sizes
- **Click to Source**: Each image is a link that opens the original photo on Unsplash

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Styling and layout
- **JavaScript (Vanilla)**: Infinite scroll logic, API integration, and DOM manipulation
- **Unsplash API**: Source of random photos

## How It Works

1. Initially loads 5 random images from the Unsplash API
2. Once all images are loaded, subsequent requests fetch 30 images at a time
3. When the user scrolls to within 1000px of the bottom of the page, the app automatically fetches and displays more images
4. A loader animation appears while images are being loaded
5. Each image is clickable and links to its source on Unsplash

## Setup & Usage

1. Open `index.html` in your web browser
2. Scroll down to see infinite scroll in action
3. Click any image to view it on Unsplash

## File Structure

- `index.html` - Main HTML structure
- `script.js` - JavaScript logic for infinite scroll and API calls
- `style.css` - Styling and layout
- `loader.svg` - Loading animation SVG

## API

This project uses the [Unsplash API](https://unsplash.com/developers) to fetch random photos. The API key is included in the `script.js` file.

