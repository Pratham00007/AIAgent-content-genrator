# AutoPublish — AI Content Generation Platform

AutoPublish is an AI-powered content generation platform that automatically drafts, formats, and validates articles and posts while ensuring compliance with company guidelines.

---

## Features

- **Instant Content Generation** — Provide a heading and description, and let AI handle the rest.
- **Compliance Validation** — A separate AI validation step checks the generated content against your company guidelines.
- **Violation Reports** — If the content fails validation, clearly identify which rules were violated and why.
- **File Upload Support** — Upload guidelines as `.txt` or `.pdf` files, or paste the text directly.
- **Markdown Rendering** — Get properly formatted content with headings, paragraphs, and lists, ready for use.
- **n8n Webhook Integration** — Connect AutoPublish to automation pipelines using n8n, Zapier, Make, or other compatible services.

---

## How It Works

### Step 1 — Define Your Topic

- Enter a **Heading** and an optional **Description**.
- Provide as much context as possible to help the AI generate more relevant and accurate content.

### Step 2 — Upload Company Guidelines

- Paste your company guidelines into the text field or upload a `.txt` or `.pdf` file.
- When you submit the form:
  1. The input data is sent to your n8n workflow.
  2. Gemini AI generates the content.
  3. A separate compliance validation step checks the generated content against your guidelines.

### Step 3 — Review the Results

- **Pass:** View the generated content in Markdown format and copy it for publishing.
- **Fail:** Review the list of violations, update your guidelines or content requirements as needed, and try again.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Vanilla HTML, CSS, JavaScript |
| Fonts | Cormorant Garamond, Jost (Google Fonts) |
| Markdown Rendering | [marked.js](<https://cdnjs.cloudflare.com/ajax/libs/marked/9.1.6/marked.min.js>) |
| AI Content Generation | Gemini AI through an n8n workflow |
| Automation | n8n Webhook |

---


## How it Looks


https://github.com/user-attachments/assets/aafe4400-a74a-459a-9bf4-dbf7ee997420



---

## Setup and Installation

### Prerequisites

Before getting started, ensure that:

- [n8n](<https://n8n.io/>) is running locally or in the cloud.
- Your n8n workflow is configured for content generation and compliance validation.
- You have a valid n8n webhook URL.

### Installation Steps

**1\. Clone the repository**

```
git clone https://github.com/Pratham00007/AIAgent-content-genrator.git
cd autopublish
```

**2\. Configure the n8n webhook URL**

Open `index.html` and locate the following line:

```
const res = await fetch('http://localhost:5678/webhook-test/content-gen', {
```

Replace the URL with your actual n8n webhook URL.

For example:

```
const res = await fetch('https://your-n8n-domain.com/webhook/content-gen', {
```

Make sure to use the correct webhook URL for your n8n environment. The `/webhook-test/` endpoint is typically used during testing, while `/webhook/` is used for an active workflow.

**3\. Run the application**

Open `index.html` in your browser.

No build process or package installation is required for the frontend.

**Note:** Depending on your browser's security restrictions and your n8n configuration, opening the HTML file directly may cause requests to fail. If that happens, serve the project using a local HTTP server and configure CORS in n8n as needed.

---

## n8n Webhook API

### Request Format

**Method:** `POST`

**Endpoint:** `/webhook-test/content-gen`

**Content-Type:** `application/json`

#### Example Request

```
{
  "heading": "The Future of Renewable Energy",
  "description": "Focus on solar and wind trends for a general audience.",
  "rules": "Avoid political opinions. Use simple language. No product promotions."
}
```

### Response Format

#### Success — Compliance Passed

```
{
  "success": true,
  "text": "# The Future of Renewable Energy\n\n...",
  "validation": {
    "passed": true,
    "summary": "All guidelines followed.",
    "violations": []
  }
}
```

#### Failure — Compliance Check Failed

```
{
  "success": false,
  "error": {
    "title": "Compliance Check Failed",
    "summary": "Content did not meet company guidelines.",
    "violations": [
      "Rule 1 violated: Political opinion detected.",
      "Rule 3 violated: Promotional language used."
    ]
  }
}
```

### API Behavior

- The frontend sends the heading, description, and company guidelines to the n8n webhook.
- The workflow generates content using Gemini AI.
- A separate validation step evaluates the generated content against the supplied rules.
- The frontend displays the generated content when validation passes or shows the reported violations when validation fails.

The examples above describe the expected API contract. Your n8n workflow must return responses in the corresponding format.

---

## Project Structure

```
autopublish/
│
├── index.html        # Main application (single-file frontend)
└── README.md         # Project documentation
```

---

## Customization

### Change the Webhook URL

Locate the `fetch(...)` call in `index.html` and replace the existing URL with your n8n webhook endpoint.

### Customize Loading Steps

Find the following elements in the HTML:

- `#lstep1`
- `#lstep2`
- `#lstep3`

Update their labels to match the steps in your n8n workflow.

### Customize Branding

The CSS variables are defined in the `:root` selector. You can change the accent color, background, and other design properties to match your brand.

```
:root {
  --accent: #c8a96e;   /* Gold accent color */
  --bg: #0d0f11;       /* Dark background */
}
```

You can also customize the fonts by updating the Google Fonts imports and the corresponding CSS font-family declarations.

---

## Future Improvements

Potential enhancements include:

- User authentication and account management.
- Saving and managing previously generated content.
- Support for additional file formats.
- Customizable compliance rules and validation settings.
- Direct publishing integrations for supported content platforms.
- Improved error handling and workflow status tracking.

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your changes.
4. Submit a pull request with a clear description of your improvements.

---



**AutoPublish** — Generate content. Validate compliance. Simplify publishing.
