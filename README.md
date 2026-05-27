# Any File Viewer#

this is a standalone universal file viewer that runs fully inside the browser. It does not need a backend, account, database, or installation. You can open local files and preview them directly on the page.

## What all it can open
Text files,image files,audio video files and pdf
 
## Features

 Drag and drop file opening
 Browse file button
 Syntax highlighting for code
 Line numbers
 Word wrap toggle
 Search inside text/code files
 Font size controls
 Light and dark mode
 Recent files list using localStorage
 Animated FileScope eyes that follow the pointer just a cool feature
 Works in the browser

## How I Built It

I built this as a fast browser-only project by keeping everything in one `index.html` file. That made it easier to test quickly because I could just open the file in the browser after every change.

I used normal browser features like `FileReader`, `localStorage`, DOM manipulation, and canvas rendering. For the parts that would take too long to build completely from scratch, I used CDN libraries: Highlight.js for code highlighting and PDF.js for PDF rendering.

My process was feature by feature: first the layout and drop zone, then text/code viewing, then special file types like JSON, Markdown, CSV, images, PDFs, audio, and video. After that I worked on polish like the animated eyes, theme toggle, search, recent files, and responsive design.


## Privacy

this does not upload files anywhere. Files are opened only in your browser, so the everything only stays on your device only.

## How to Use

1. Open `index.html` in Chrome or Edge.
2. Drag a file into the drop zone or click Browse File.
3. Use the toolbar to search, copy, download, change font size, or switch views.

## what all i learned

While building this project I learned how browser apps can work without a backend. I used the FileReader API to read files from the user's computer and learned that the browser can preview many file types by itself.

I learned more about HTML structure, CSS layout, and JavaScript DOM updates. I used flexbox and grid for the layout, CSS variables for the theme colors, and media queries to make the page work on smaller screens.

I also learned how different file types need different handling. Text and code files can be shown as lines, JSON can be parsed into a tree, CSV files can become tables, images can be shown with zoom, and PDFs need a library like PDF.js.

The hardest part was making the app feel polished and mordern instead of just functional. I worked on the toolbar, status bar, recent files, dark/light mode, error messages, and even did animated eyes that follow the cursor just to make the app cool looking and i saw this eyes in some websites too so i tried it.

This project helped me understand a lot thanks.