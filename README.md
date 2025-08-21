# 🚀 LinkedIn Post Generator (n8n + OpenAI)

The **LinkedIn Post Generator** is a fully automated workflow built in **n8n**, powered by **OpenAI Chat Models**.  
It generates LinkedIn post descriptions, creates AI-based images, and publishes posts automatically — with confirmation via email.

---

## 🧠 Workflow Functionality

- Accepts **content ideas** from a form
- Uses **OpenAI GPT models** to:
  - Create LinkedIn post text
  - Generate image prompt
  - Suggest post title
- Calls an **image generator API** (e.g., Replicate, Stability, DALL·E)
- Publishes the content to LinkedIn
- Sends a **confirmation email**

---

## 🖼 Workflow Preview

![Workflow Screenshot](Screenshot.png)

---

## 🔧 Setup Instructions

1. **Import the Workflow**  
   - In n8n, click **Import**, then upload `linkedin-post-generator.json`.

2. **Connect Your Accounts**
   - **OpenAI API Key** → Chat Model nodes
   - **Image API** → Image generator node
   - **LinkedIn API** (currently deactivated in sample, enable when configured)
   - **Gmail API** → Send confirmation email

3. **Customize the Workflow**
   - Adjust prompt styles for LinkedIn tone
   - Modify email recipient/sender
   - Update LinkedIn integration token

---

## 💡 Example Use Cases

- Marketing teams automating LinkedIn posts  
- Solopreneurs boosting social presence  
- Agencies scaling content creation  

---

## 📦 Requirements

- Active **n8n** instance (local or hosted)
- **OpenAI API Key**
- Image generation API key (e.g., Replicate, Stability, OpenAI DALL·E)
- Gmail or SMTP setup
- LinkedIn API access

---

## 📩 Contribute or Extend

Fork this and build your own:

- Twitter/X Post Generator  
- Instagram Caption + Image Generator  
- Automated Blog-to-LinkedIn repurposing  

---
