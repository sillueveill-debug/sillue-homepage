# Sillue Homepage — GitHub + Netlify + Decap CMS

A responsive Sillue wedding photography website. Content is editable in Decap CMS at `/admin/`; the site reads `content/site.json`.

## Deploy
1. Import `sillueveill-debug/sillue-homepage` into Netlify.
2. Set the publish directory to `.` and leave the build command empty.
3. Configure GitHub OAuth for Decap CMS using the current Decap GitHub backend documentation.
4. Replace `YOUR-NETLIFY-SITE.netlify.app` in `admin/config.yml` with the deployed Netlify hostname.
5. Redeploy, then open `/admin/`.

Netlify Git Gateway is not used. CMS authentication requires a correctly configured OAuth provider.

## Editable in CMS
Homepage copy, portfolio gallery images/captions, MAIN/BASIC service cards, booking steps, Kakao Channel URL, and footer copy.