# 📁 File Sharer

A simple web application to upload and share files directly to your GitHub repository.

## Features

✨ **Drag & Drop Upload** - Drag files or click to select
📤 **Direct GitHub Upload** - Files uploaded directly to your repo
🔍 **View Files** - Browse all uploaded files
⚡ **Fast & Easy** - No backend server needed
📱 **Responsive Design** - Works on desktop and mobile

## How to Use

### 1. Generate a GitHub Token

1. Go to [GitHub Settings → Tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Select these scopes:
   - `repo` - Full control of private repositories
4. Click "Generate token"
5. Copy your token (you won't see it again!)

### 2. Use the App

1. Open `index.html` in your browser
2. Paste your GitHub token when prompted
3. Drag & drop files or click the upload box
4. Click "View Button" to see all uploaded files

## File Structure

```
file-sharer/
├── index.html      # Main HTML file
├── style.css       # Styling
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## How It Works

1. **Upload**: Files are uploaded to the `uploaded-files/` folder in your repository
2. **View**: Click the "View Button" to fetch and display all uploaded files
3. **Download**: Click the download link to get any uploaded file

## Security Notes

⚠️ **Important**: Keep your GitHub token private!
- Don't share your token with anyone
- Tokens are stored in browser's localStorage (local machine only)
- Clear localStorage to remove your token

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE: ❌ Not supported

## Limitations

- Maximum file size: 100 MB (GitHub API limit)
- Maximum request size: 100 MB
- Rate limit: 5,000 requests/hour (authenticated)

## Troubleshooting

### "Upload failed" error
- Check your GitHub token is valid
- Ensure token has `repo` scope
- Check repository name is correct

### "Files not found"
- Make sure at least one file has been uploaded
- Check you have the correct permissions

### Token not working
- Go to [GitHub Settings → Tokens](https://github.com/settings/tokens)
- Delete the old token
- Create a new one with proper scopes

## License

Free to use and modify
