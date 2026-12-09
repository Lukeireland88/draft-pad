# Draft Pad

Draft Pad is a simple browser-based scratchpad for polishing Slack messages, emails and other short drafts with Microsoft Edge’s built-in writing assistance.

## How to use it

1. Open Draft Pad in Microsoft Edge and paste or type your draft.
2. Highlight the passage you want to improve, or click **Select all** to highlight the entire draft.
3. Right-click the selection and choose **Rewrite with Copilot** if Edge offers it.
4. Review and apply the suggestion, then click **Copy draft** to take the revised text back to Slack or wherever you’re writing.

The editor shows a live word and character count, follows your device’s light or dark setting, and confirms before clearing a draft.

## If Rewrite is missing

Try selecting a full sentence and check **Writing assistance** in Edge Settings. Availability depends on your Edge profile, account and any workplace policies. Draft Pad uses a standard text box, and Edge provides the rewrite menu. See [Microsoft’s Writing Assistance guide](https://support.microsoft.com/en-gb/edge/microsoft-edge-inline-compose-responsible-ai-faq).

## Privacy

Draft Pad itself has no server-side processing, analytics or draft storage. Draft text stays in the editor until you copy it or invoke a browser feature. Microsoft Edge handles any text you choose to rewrite according to its own settings and policies. Use your workplace’s approved writing tools for confidential or customer information.

## Run locally or publish

Open the HTML file directly in a browser. Everything is in one file, with no dependencies or build step.

1. Save the HTML as `index.html` in the root of your GitHub repository.
2. Go to **Settings → Pages** and choose **Deploy from a branch**, then select **`main`** and **`/ (root)`**.
3. For a custom subdomain such as `draft.irelanl.com`, enter it under **Custom domain** and add a DNS `CNAME` for `draft` pointing to `YOUR-GITHUB-USERNAME.github.io`.
4. Once GitHub validates the domain and provisions the certificate, enable **Enforce HTTPS**.

See [GitHub’s custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
