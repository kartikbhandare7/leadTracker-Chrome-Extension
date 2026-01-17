LeadTracker-Chrome-Extension 🚀

A lightweight Chrome extension to save, manage, and organize your leads (web URLs) directly from your browser — perfect for sales, research, bookmarking, and productivity.

📌 Overview

LeadTracker allows you to quickly save links, view them later, and manage your list of leads without leaving your active tab. Everything is stored locally within your browser using Chrome’s extension APIs.

This extension works fully offline and runs entirely in the browser—no backend or database required.

📦 Project Structure
leadTracker-Chrome-Extension/
├── manifest.json       → Chrome extension metadata
├── index.html          → Popup UI for the extension
├── script.js           → JavaScript logic handling lead saving/display
├── style.css           → Styles for the popup UI
├── icon.png            → Extension icon
└── README.md           → This file

🔧 Features

📥 Save current tab URLs with a click

📝 Manual input for adding custom leads

📋 View saved leads within the popup

❌ Delete unwanted leads (e.g., clear all)

💾 Uses localStorage to persist leads across sessions

The basic UX is similar to “Leads tracker” Chrome extensions where you can save your active tab URL or typed URL and manage it later.

🚀 How to Install (Locally)

Clone the repository

git clone https://github.com/kartikbhandare7/leadTracker-Chrome-Extension.git


Open Chrome and go to Extensions

Navigate to chrome://extensions in the address bar

Enable Developer Mode

Toggle the switch in the top right

Load Unpacked Extension

Click Load unpacked and select this project’s directory

Use the Extension

Click the extension icon and start saving leads!

🧠 Usage Instructions

Save Active Tab — Click a button in the popup to store the current tab’s URL

Add Custom URL — Enter any link manually and save

View Leads — All saved leads appear in a list

Delete All — Clear the entire leads list with a click

This pattern is typical of simple “lead saving” Chrome extensions where leads are URLs of tabs or input entries.

🛠️ How It Works

The extension uses Chrome extension APIs and localStorage for persistence

The popup (HTML + CSS) displays UI buttons and list of saved entries

JavaScript handles events (save button clicks, display logic, clear list)

💡 Ideas for Improvement

Want to expand this project later? Consider adding:

📍 Categories/tags for leads

🔍 Search/filter UI for saved links

⏱️ Timestamps for when leads were added

🔁 Sync with cloud storage or API

📦 Export/Import leads as CSV/JSON

🤝 Contributing

Contributions are welcome! Feel free to:

improve UI/UX

add new features

fix bugs

write tests

Just open a pull request or submit an issue.

📄 License

Add your license here (e.g., MIT, Apache-2.0) if applicable.
