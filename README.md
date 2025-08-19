# 🚀 n8n Automation Workflow: Crypto Prices → Google Sheets + Email Alerts

This is an **n8n automation workflow**. 
It fetches cryptocurrency prices from the CoinGecko API, logs them into Google Sheets, and sends automatic email alerts when an error occurs.

---

## ✅ Features
- Fetch crypto prices every hour.
- Save Coin, Price, Status, and Time into Google Sheets.
- Email notification (via Gmail) if the API fails or returns no data.
- Error handling built into the workflow.

---

## 🛠️ Workflow Steps
1. **Schedule Trigger** → runs every hour.  
2. **HTTP Request** → gets live data from CoinGecko.  
3. **Code Node** → processes data & adds error handling.  
4. **IF Node** → checks if an error occurred.  
5. **Gmail Node** → sends an error email if needed.  
7. **Google Sheets Node** → saves everything into the sheet.  

---

## 📷 Workflow Screenshot
*(![alt text](workflow-1.png))*

---

## 📂 Files
- `n8n_workflow.json` → Exported n8n workflow.
- `workflow.png` → Screenshot of the workflow.

---

## 🔄 How to Import & Run this Workflow
If you want to try this workflow on your own **n8n** instance:

1. **Download the JSON file**  
   - From this repository: `crypto-workflow.json`.

2. **Open n8n**  
   - Go to your n8n dashboard.

3. **Create a new workflow**  
   - Click **+ New Workflow**.

4. **Import from file**  
   - Click the menu (⋮) in the top-right.  
   - Select **Import from File**.  
   - Upload the `crypto-workflow.json`.

5. **Check and configure credentials**  
   - Update your **Google Sheets** and **Gmail** credentials in the relevant nodes.  
   - Make sure they are connected correctly.

6. **Execute the workflow**  
   - Click **Execute Workflow** (green button).  
   - The data will be fetched, logged into Google Sheets, and if there’s an error, you’ll receive an email notification.

---

