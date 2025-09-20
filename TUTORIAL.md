# HTML & CSS Tutorial: Build Your First Website

## 🎯 Learning Approach: Learn by Building

This tutorial will guide you through building your own website from scratch. You'll write every line of code yourself!

## 📋 Prerequisites
- A text editor (VS Code, Notepad++, or even Notepad)
- A web browser (Chrome, Firefox, Safari, or Edge)
- No prior coding experience needed!

---

## 🚀 Project 1: Your Personal Card (30 minutes)

### Step 1: Create Your First HTML File
1. Open your text editor
2. Create a new file called `my-card.html`
3. Type this EXACT code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Card</title>
</head>
<body>
    <h1>Hello, I'm [Your Name]</h1>
    <p>I'm learning web development!</p>
    <p>My favorite color is: [Your favorite color]</p>
    <p>I love: [Something you love]</p>
</body>
</html>
```

4. Save the file
5. Open it in your browser by double-clicking the file

**What you learned:** Basic HTML structure, headings, paragraphs

---

## 🎨 Project 2: Add Some Style (45 minutes)

### Step 2: Add CSS to Make It Pretty
1. In the same `my-card.html` file, add this inside the `<head>` section (after the `<title>` line):

```html
<style>
    body {
        font-family: Arial, sans-serif;
        background-color: #f0f0f0;
        text-align: center;
        padding: 50px;
    }
    
    h1 {
        color: #333;
        font-size: 2.5em;
    }
    
    p {
        color: #666;
        font-size: 1.2em;
        margin: 20px 0;
    }
</style>
```

2. Save and refresh your browser

**What you learned:** CSS styling, colors, fonts, spacing

---

## 🏠 Project 3: Build a Simple Homepage (1 hour)

### Step 3: Create a Complete Homepage
1. Create a new file called `homepage.html`
2. Write this code yourself (don't copy-paste!):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Homepage</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        
        header {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }
        
        nav {
            background-color: #444;
            padding: 10px;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 20px;
        }
        
        main {
            padding: 20px;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .card {
            background-color: white;
            padding: 20px;
            margin: 20px 0;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Website</h1>
        <p>This is my first website!</p>
    </header>
    
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
    
    <main>
        <div class="card">
            <h2>About Me</h2>
            <p>Write something about yourself here...</p>
        </div>
        
        <div class="card">
            <h2>My Hobbies</h2>
            <p>List your hobbies here...</p>
        </div>
        
        <div class="card">
            <h2>Contact Me</h2>
            <p>Your email: your.email@example.com</p>
        </div>
    </main>
</body>
</html>
```

**What you learned:** Complete webpage structure, navigation, cards, layout

---

## 📝 Project 4: Add a Contact Form (45 minutes)

### Step 4: Create an Interactive Form
1. Create a new file called `contact.html`
2. Build this form yourself:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Me</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 50px auto;
            padding: 20px;
            background-color: #f9f9f9;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        input, textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        
        button {
            background-color: #007bff;
            color: white;
            padding: 12px 24px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>
    <h1>Contact Me</h1>
    <p>Send me a message!</p>
    
    <form>
        <div class="form-group">
            <label for="name">Your Name:</label>
            <input type="text" id="name" name="name" required>
        </div>
        
        <div class="form-group">
            <label for="email">Your Email:</label>
            <input type="email" id="email" name="email" required>
        </div>
        
        <div class="form-group">
            <label for="message">Message:</label>
            <textarea id="message" name="message" rows="5" required></textarea>
        </div>
        
        <button type="submit">Send Message</button>
    </form>
</body>
</html>
```

**What you learned:** Forms, input types, styling form elements

---

## 🎯 Project 5: Make It Responsive (30 minutes)

### Step 5: Add Mobile-Friendly Design
1. Add this CSS to your `homepage.html` (inside the `<style>` section):

```css
/* Add this at the end of your existing CSS */
@media (max-width: 768px) {
    body {
        padding: 10px;
    }
    
    nav a {
        display: block;
        margin: 10px 0;
        text-align: center;
    }
    
    main {
        padding: 10px;
    }
    
    .card {
        margin: 10px 0;
    }
}
```

**What you learned:** Responsive design, media queries

---

## 🎨 Project 6: Add Your Own Style (45 minutes)

### Step 6: Customize Everything
Now it's time to make it YOURS! Try these challenges:

1. **Change the colors:**
   - Pick your favorite color scheme
   - Update the background colors
   - Change text colors

2. **Add your own content:**
   - Write about yourself
   - Add your real hobbies
   - Include your actual contact info

3. **Experiment with fonts:**
   - Try different font families
   - Change font sizes
   - Add font weights

4. **Add images:**
   - Find a photo of yourself
   - Add it to your homepage
   - Style it with CSS

---

## 🚀 Project 7: Create a Portfolio (1 hour)

### Step 7: Build Your Portfolio
Create a new file called `portfolio.html` and build:

1. **Header section** with your name and title
2. **About section** with your story
3. **Skills section** with your abilities
4. **Projects section** with 3 fake projects
5. **Contact section** with your info

Use everything you've learned:
- HTML structure
- CSS styling
- Responsive design
- Forms (optional)

---

## 📚 Learning Checklist

After completing these projects, you should be able to:

### HTML Skills
- [ ] Create a basic HTML document
- [ ] Use headings (h1, h2, h3)
- [ ] Write paragraphs and lists
- [ ] Create links and images
- [ ] Build forms with different input types
- [ ] Structure content with divs and sections

### CSS Skills
- [ ] Style text (color, size, font)
- [ ] Add background colors
- [ ] Create margins and padding
- [ ] Style buttons and forms
- [ ] Use CSS classes
- [ ] Make responsive designs

### General Skills
- [ ] Write code from scratch
- [ ] Debug simple errors
- [ ] Plan a webpage layout
- [ ] Test in different browsers
- [ ] Organize your code

---

## 🎯 Next Steps

Once you've completed these projects:

1. **Show your work** to someone else
2. **Get feedback** on your designs
3. **Try new things** - experiment!
4. **Build more projects** - the sky's the limit!

## 💡 Tips for Success

1. **Type everything yourself** - don't copy-paste
2. **Make mistakes** - that's how you learn!
3. **Experiment** - try changing things
4. **Ask questions** when you're stuck
5. **Practice daily** - even 30 minutes helps

---

## 🆘 When You Get Stuck

1. **Check your spelling** - HTML and CSS are case-sensitive
2. **Look at the browser console** - it shows errors
3. **Compare with examples** - see what's different
4. **Take a break** - sometimes fresh eyes help
5. **Ask for help** - don't struggle alone!

---

**Remember:** Every expert was once a beginner. The key is to keep building and learning! 🚀
