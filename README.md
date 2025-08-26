# Excel Bar Number Filter

A simple web utility that processes Excel files by removing rows where the "Bar Number" column is empty.

## Features

- **Browser-only processing** - No data is sent to any server
- **Drag and drop support** - Easy file upload
- **Automatic download** - Get your filtered file instantly
- **GitHub Pages ready** - Easy deployment

## How to Use

1. Open the web page
2. Drag and drop your Excel file or click "Select File"
3. The tool will automatically find the "Bar Number" column
4. Rows with empty Bar Number values will be removed
5. Download the filtered file with "_filtered" added to the filename

## Deployment to GitHub Pages

1. Create a new GitHub repository
2. Upload the `index.html` file to the repository
3. Go to repository Settings → Pages
4. Select "Deploy from a branch" and choose "main"
5. Your utility will be available at `https://yourusername.github.io/repositoryname`

## Technical Details

- Uses SheetJS library for Excel file processing
- Supports both .xlsx and .xls formats
- All processing happens client-side for privacy
- Responsive design works on desktop and mobile

## Browser Compatibility

Works in all modern browsers that support:
- FileReader API
- HTML5 drag and drop
- ES6 JavaScript features