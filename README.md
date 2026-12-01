# Private API Client — policy website

Public information pages for a personal, single-operator API client.

## Pages

- Homepage: https://utkars8055.github.io/policy/
- Privacy policy: https://utkars8055.github.io/policy/privacy/
- Terms of use: https://utkars8055.github.io/policy/terms/
- Data deletion: https://utkars8055.github.io/policy/data-deletion/

## Enable GitHub Pages

In this repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub will publish the site at the homepage URL above after its Pages deployment finishes.

The repository is public. Everything in the published site is public.

## Before production OAuth verification

This policy uses the working app name **Private API Client**. Make the OAuth consent-screen app name match the homepage, or update the homepage and policy to match the real app name.

The actual app's enabled Google API scopes, token handling, data storage locations, retention period, and any backend or external processors were not provided when this site was drafted. The privacy policy therefore describes the intended single-operator setup and the possible storage locations rather than asserting a local-only architecture. Before distributing the app or requesting Google's production/brand verification, review the policy against the actual code and deployment and replace any broad storage description with precise details.

Google production brand verification requires a publicly accessible, relevant homepage and a privacy policy that accurately explains how Google data is accessed, used, stored, and shared. A GitHub Pages hostname is a convenient testing URL, but Google may require a domain you own and can verify for production verification.