# Laitmawroh Ramkheng village website

CIP Group 17 can edit pages, review photos and propose changes here. The cooperative publishes through WordPress.com using the Assembler theme. Mustar can keep using the visual editor on his own phone or laptop.

[Visit the public website](https://laitmawrohramkheng.wordpress.com/) · [Open WordPress](https://laitmawrohramkheng.wordpress.com/wp-admin/) · [Mustar’s one-page guide](guides/mustar-one-page.pdf)

## Work with the final site

The live Weikyllang page features the five-photo walk. The homepage and trek use the WordPress Cover block’s fixed background for scrolling. Keep the background photo selected at full size. [Download the 27 full-resolution photos](media/photo-originals.md). Use the Spot and Event template drafts to add listings. Mustar can publish approved changes directly in WordPress.

[Invite a WordPress editor](https://laitmawrohramkheng.wordpress.com/wp-admin/users.php) · [Manage GitHub collaborators](https://github.com/alphazonix/laitmawroh-ramkheng-website/settings/access) · [Editor handbook (sign-in required)](https://laitmawrohramkheng.wordpress.com/website-handbook/)

## Start here

| I want to… | Open |
| --- | --- |
| Change the text visitors see on a product card | [Potato chips](wordpress/pages/products/potato-chips/page.json) or [orange squash](wordpress/pages/products/orange-squash/page.json). Edit the `excerpt` field. Both the catalogue and the product page use it. |
| Edit a page or trek description | [Pages](wordpress/pages). Open the matching folder and its `blocks.html`. The folders follow public URLs. The front page is in [home](wordpress/pages/home). |
| Change directions or a stay listing | [How to reach](wordpress/pages/how-to-reach) · [Stays nearby](wordpress/pages/stays) |
| Add a product | [Product template](wordpress/drafts/product-template). In WordPress, duplicate the draft and set its parent to **Village products**. Set a title, excerpt and featured photo. When published, the catalogue lists it automatically. |
| Suggest a photo or a scrolling layout | [Photo walk](design/photo-walk.md) · [Mobile layout proposal](design/mobile-preview.pdf) · [New group photos](media/candidates) |
| Change the shared menu or header | [Menu](wordpress/navigation/village-navigation.html) · [Header](wordpress/theme/parts/header.html) |
| Suggest an update without editing files | On GitHub, open **Issues → New issue → Website change**. Add the proposed wording or photo and name the affected page. |

The saved snapshot `wordpress-snapshot-2026-11-29` contains the original export of all 13 public pages, the draft product template, shared navigation, customised template and header/footer, and 24 published photos. The later commit adds nine group photos for review and the confirmed chip details. **Plain Salted and Chat Masala each come in 25 g packets.** The public catalogue shows **Coming soon online**. The cooperative can confirm in-person stock, prices and contact availability separately.

## From a team edit to the live site

1. **Propose.** In GitHub, open a file, choose the pencil, and commit your edit to a new branch. Open a pull request and name the WordPress page. A teammate can also submit the same change using the issue form.
2. **Protect current work.** The publisher opens the actual WordPress page and compares its current text and excerpt with the version the edit started from. Bring any newer edits by Mustar into the branch. For a site-wide change, export the content and media and save the current shared header or template first.
3. **Test on the private copy.** For text edits, change the words in the WordPress visual editor. To transfer a whole block layout, use the matching page’s **⋮ → Code editor**, paste the contents of `blocks.html`, switch back to the visual editor and preview. Copy the title and excerpt from `page.json` into their matching fields. On another WordPress installation, reselect the local featured image, catalogue parent, navigation menu and internal page links. WordPress gives these items new IDs on a different site.
4. **Review and publish.** Try the changed page on a narrow phone with enlarged text. Test its buttons, map and menu, as applicable. Add the preview or a screenshot to the pull request. After approval, merge it, apply the reviewed edit to the matching live page, and check its public URL signed out. A product excerpt should match on the item and catalogue. A GitHub merge records the group’s edit. WordPress **Save** publishes it on this free site.
5. **Undo.** Use WordPress page revisions to restore a page, or restore the saved blocks and excerpt from the earlier Git revision. For a shared header or menu, restore its matching saved file on the private copy first. Revert the corresponding pull request to keep GitHub in step.

Mustar can edit directly in WordPress. After an edit, a teammate can copy the new content from the page’s code editor into its `blocks.html` file and its page settings into `page.json`, then open a pull request. Each collaborator uses their own login. Mustar can give a trusted publisher the WordPress **Editor** role for pages and products. A WordPress administrator handles shared theme templates.

[WordPress content export](https://wordpress.com/support/export/) · [Export media](https://wordpress.com/support/export-your-media-library/) · [Editing blocks and code](https://wordpress.com/support/code/) · [WordPress.com GitHub deployment plans](https://wordpress.com/support/github-deployments/)

## Give the group access

If you received the ZIP, unzip it and add the **laitmawroh-ramkheng-website** folder to GitHub Desktop using **File → Add Local Repository**. Choose **Publish repository** and select **Keep this code private**. If the repository already exists online, use its existing link. On GitHub, the owner can open **Settings → Collaborators → Add people** and select each teammate’s GitHub username. They can contribute after accepting.

[GitHub guide to adding collaborators](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)
