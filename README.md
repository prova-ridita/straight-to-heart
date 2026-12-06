git clone [https://github.com/CatHaxor/Root-Access-To-Heart.git](https://github.com/CatHaxor/Root-Access-To-Heart.git)
cd Root-Access-To-Heart
2️⃣ Run Locally
Since this is a static website, you don't need any backend.

Simply double-click index.html to open it in your browser.

Or use VS Code Live Server extension.

⚙️ Customization Guide (Hack It Your Way)
Want to use this for your special person? Follow these steps to modify the content in index.html.

📞 1. Change WhatsApp Number
To receive the date plans on your phone, you must update the phone number.

Open index.html.

Scroll down to the <script> section at the bottom.

Find the sendToWhatsapp() function and replace the number:

JavaScript
// Replace with your WhatsApp number (Country Code + Number)
const phoneNumber = "8801XXXXXXXXX"; 
🖼️ 2. Change Images
To replace the kitten photo or the rose bouquet:

Search for <img src="..."> in the code.

Replace the link with your own image URL (or local path).

HTML
<img src="YOUR_PHOTO_LINK_HERE.jpg" alt="My Valentine">
🎵 3. Change Background Music
To use your favorite song:

Put your mp3 file in the project folder and name it music.mp3.

Or, change the source in the HTML:

HTML
<audio id="bgMusic" loop src="your-song-name.mp3"></audio>
✍️ 4. Edit Text (Letter & Promises)
Search for "Gift 1" to edit the Love Letter text.

Search for "My_Promises" to edit the promise list.

📡 Deployment
You can deploy this for free on Vercel, Netlify, or GitHub Pages.

Upload the code to your GitHub.

Go to Vercel or Netlify.

Import your repository and click Deploy.

Get your live link (e.g., your-name.vercel.app)!

👨‍💻 Author
Abdulla (CatHaxor) Cybersecurity Expert & Pentester

💻 Profession: Cybersecurity Expert & Pentester

🌐 Location: Dhaka, Bangladesh

🛡️ Skills: Web Pentesting, Cracking, Bug Hunting, Tool Development

<div align="center"> <sub>Built with 💻 and ❤️ by CatHaxor. Access Granted.</sub> </div>
