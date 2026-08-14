One Last Thing ❤️

An interactive cinematic love-letter website built with HTML, CSS, and JavaScript. The project turns a simple message into a small emotional web experience with animations, music, themes, favorites, celebration effects, and image sharing.

✨ Features

💌 Personalized love letter with name input

✍️ Typewriter-style letter reveal

🎨 Romantic, Playful, Deep, and Dreamy themes

🎵 Background music with volume control

💖 Interactive Yes / No buttons

🎉 Celebration modal with confetti and floating hearts

⭐ Save favorite messages using localStorage

📋 Copy the current letter

💾 Save the letter as a text file

🖨 Print the letter

📸 Generate and share the letter as an image

📱 Responsive design for desktop and mobile

✨ Animated background video and visual effects

🌙 Remembers selected theme, name, favorites, and interaction preferences

🛠️ Technologies Used

HTML5

CSS3

JavaScript (ES6+)

Google Fonts: Poppins, Inter, Dancing Script

HTML2Canvas for generating the shareable letter image

LocalStorage API for saving preferences and favorites

Web Share API for native image sharing where supported

📁 Project Structure

one-last-thing/
│
├── index.html
├── background.mp4
├── romantic.mp3
└── README.md

🚀 How to Run

1. Clone the repository

git clone https://github.com/YOUR-USERNAME/one-last-thing.git
cd one-last-thing

2. Open in VS Code

Open the project folder in Visual Studio Code.

3. Start the website

Use the Live Server extension in VS Code.

Right-click index.html → Open with Live Server

Running through Live Server or an HTTPS deployment is recommended for browser features such as native sharing.

🎵 Add Your Own Media

Place these files in the project root:

background.mp4
romantic.mp3

The website uses the video as its animated background and the MP3 as background music.

📸 Share as Photo

The Share feature creates a visual PNG version of the current letter.

On supported mobile browsers, the PNG can be sent to the device's native share sheet, where apps such as WhatsApp or other compatible apps may appear.

When image-file sharing is not supported, the website falls back to downloading:

love-letter.png

Which apps appear in the native share sheet depends on the device, browser, operating system, and installed apps.

💾 Local Storage

The project uses browser localStorage to remember information such as:

love_name
love_theme
love_favorites
love_autoplay
love_start_date

No backend or database is required.

📱 Responsive Design

The interface adapts to desktop, laptop, tablet, and mobile screens.

The two-column desktop layout becomes a single-column mobile layout on smaller screens.

🎨 Customization

Change the main colors

Edit the variables inside :root:

--accent: #ff4d6d;
--accent-2: #ff8fa3;
--accent-soft: #ffd6e0;

Change the main letter

Edit the message inside openLetter():

const message = `Your message here...`;

Add or edit quotes

Update the library array:

const library = [
  {
    id: 1,
    text: "Your quote here.",
    mood: "romantic"
  }
];

🌐 Deployment

This project can be deployed using:

GitHub Pages

Netlify

Vercel

For the best mobile sharing experience, use an HTTPS deployment.

❤️ Purpose

This project combines web design, JavaScript interactions, animation, music, and emotion into a single interactive frontend experience.

👨‍💻 Author

Surya Kiran

Frontend Development • HTML • CSS • JavaScript

📄 License

This project is available for personal and educational use.

Made with a little courage, a lot of feelings, and one last thing ❤️
