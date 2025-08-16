# Case Time & Labor Cost Widget

A self-contained HTML/JS calculator you can embed in PowerPoint via the **Web Viewer** add-in, or run in any modern browser.

## Quick Deploy on GitHub Pages (3–5 minutes)

1. Create a **public** repository on GitHub (e.g., `case-widget`) and add a README.
2. Click **Add file → Upload files** and upload **all files** from this ZIP (the HTML and this README) to the **root** of the repository.
3. Go to **Settings → Pages**.
4. Under **Source**, select **Deploy from branch**.  
   - **Branch**: `main`  
   - **Folder**: `/ (root)`  
5. Click **Save**. Wait ~1–2 minutes.
6. Your site will be live at:  
   `https://<your-username>.github.io/<repo-name>/case_time_cost_widget.html`

> Example: `https://yourname.github.io/case-widget/case_time_cost_widget.html`

## Using in PowerPoint

- **Windows Desktop PowerPoint**: **Insert → Get Add-ins → Web Viewer**. Paste the URL above.
- **PowerPoint for Web**: Use the **Web Viewer** add-in if available in your tenant; otherwise hyperlink to the URL.
- **If Add-ins are blocked**: Open the URL in your browser during the presentation and Alt+Tab.

## URL Parameters (Optional)

You can prefill the widget via query parameters:

```
?cases=600&t_dl=1.8&t_lms=2.4&staff=6&wage=30
```

Example full URL:

```
https://<your-username>.github.io/<repo-name>/case_time_cost_widget.html?cases=1000&t_dl=1.5&t_lms=2.0&staff=8&wage=35
```

## CSV Export

Use the **Export results (CSV)** button to download a snapshot of inputs and outputs.

## Local Testing

Open `case_time_cost_widget.html` directly in Chrome, or start a local server:

```bash
python -m http.server 8000
# then visit http://localhost:8000/case_time_cost_widget.html
```

---

If you need branding (logo/colors) or new metrics (weekly/monthly totals, automation savings), you can update the HTML file directly—it’s a single, self-contained file.
