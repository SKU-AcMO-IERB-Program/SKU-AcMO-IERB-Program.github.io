# ຫຼັກສູດນານາຊາດ ມະຫາວິທະຍາໄລ ສະຫວັນນະເຂດ · SKU International Program website

ເວັບໄຊຂອງຫຼັກສູດນານາຊາດ ມະຫາວິທະຍາໄລ ສະຫວັນນະເຂດ ບໍລິຫານໂດຍຫ້ອງການຄຸ້ມຄອງວິຊາການ.
Website of the International Program, Savannakhet University, managed by the Academic Management Office.

## ໂຄງສ້າງ / Structure

- `index.html` : ເວັບທັງໝົດຢູ່ໃນໄຟລ໌ດຽວ (ລາວ / English) ບໍ່ຕ້ອງຕິດຕັ້ງຫຍັງ. The whole site in a single file; no build step.
- `news.json` : ຂ່າວ ແລະ ກິດຈະກຳ (ແກ້ໄຂໄຟລ໌ນີ້ເພື່ອເພີ່ມຂ່າວ). News and activities: edit this file to add news.
- `admin.html` + `config.yml` : ໜ້າຂຽນຂ່າວໃນເວັບ (ເປີດ `…/admin.html`). Browser-based news editor (Sveltia CMS).
- `news-images/` : ໂຟລເດີເກັບຮູບປະກອບຂ່າວ. Folder for news photos.
- `.nojekyll` : ບອກ GitHub Pages ໃຫ້ສະແດງໄຟລ໌ຕາມທີ່ມີ. Tells GitHub Pages to serve the file as it is.

## ວິທີເປີດເວັບ / How to publish (GitHub Pages)

1. ອັບໂຫຼດໄຟລ໌ `index.html`, `news.json`, `.nojekyll` ແລະ ໂຟລເດີ `news-images` ເຂົ້າ repository (Add file → Upload files). Upload these files and the folder to the repository.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
3. ລໍຖ້າ 1–2 ນາທີ ແລ້ວເປີດລິ້ງ `https://<username>.github.io/<repository>/`. Wait 1–2 minutes, then open the link above.

## ວິທີອັບເດດ / How to update

ອັບໂຫຼດ `index.html` ຊື່ເດີມທັບໄຟລ໌ເກົ່າ ແລ້ວກົດ Commit changes. Upload a new `index.html` with the same name and commit.

## ວິທີຂຽນຂ່າວຜ່ານໜ້າຂຽນຂ່າວ / Writing news with the editor page

1. ເປີດ `https://<ເວັບໄຊ>/admin.html` ແລ້ວກົດ **Sign In Using Access Token**. Open `/admin.html` and click **Sign In Using Access Token**.
2. ສ້າງ token ຕາມລິ້ງໃນໜ້ານັ້ນ (GitHub fine-grained token ສະເພາະ repository ນີ້, ສິດ **Contents: Read and write**, ຕັ້ງວັນໝົດອາຍຸ). ວາງ token ໃນຊ່ອງ. Create the token via the link on that page (this repository only, Contents: Read and write, with an expiry date) and paste it.
3. ເລືອກ **ເວັບໄຊ → ຂ່າວ ແລະ ກິດຈະກຳ** ແລ້ວກົດ **Add** ເພື່ອເພີ່ມຂ່າວ, ຕື່ມແບບຟອມ, ອັບຮູບ, ກົດ **Save**. Choose the news entry, add an item, fill the form, upload a photo and Save.
4. ລໍຖ້າ 1–2 ນາທີ ຂ່າວຈະຂຶ້ນເວັບ. Wait 1–2 minutes for the site to update.

ໝາຍເຫດ: ຢ່າສົ່ງ token ໃຫ້ຜູ້ອື່ນ ແລະ ຢ່າໃສ່ token ໃນແຊັດ. ຜູ້ຂຽນຂ່າວຕ້ອງມີບັນຊີ GitHub ທີ່ໄດ້ຮັບສິດຂຽນໃນ repository. ຖ້າປ່ຽນຊື່ບັນຊີ ຫຼື repository ໃຫ້ແກ້ແຖວ `repo` ໃນ `config.yml`. Never share the token. Editors need a GitHub account with write access. If the account or repository is renamed, update the `repo` line in `config.yml`.

## ວິທີເພີ່ມຂ່າວດ້ວຍມື / How to add news by hand (alternative)

1. ເປີດ `news.json` ໃນ GitHub ແລ້ວກົດໄອຄອນດິນສໍ ✏️ (Edit). Open `news.json` on GitHub and click the pencil icon.
2. ເພີ່ມຂ່າວໃໝ່ໄວ້ **ທ້າຍສຸດ** ກ່ອນເຄື່ອງໝາຍ `]` ຂອງ `"items"` (ໃສ່ `,` ທ້າຍຂ່າວກ່ອນໜ້າ). Add the new item at the **end** of `"items"`, just before its closing `]`, and put a `,` after the previous item.
3. ກົດ **Commit changes** ແລ້ວລໍຖ້າ 1–2 ນາທີ. Click **Commit changes** and wait 1–2 minutes.

ຕົວຢ່າງ / Template:

```json
  {
    "date": "2026-12-20",
    "tag_lo": "ກິດຈະກຳ",
    "tag_en": "Activity",
    "title_lo": "ຫົວຂໍ້ຂ່າວ",
    "title_en": "News title",
    "text_lo": "ເນື້ອໃນຂ່າວສັ້ນໆ",
    "text_en": "Short news text",
    "link": "",
    "link_text_lo": "",
    "link_text_en": "",
    "image": ""
  }
```

- `date` : ປີ-ເດືອນ-ວັນ ເຊັ່ນ `2026-12-20`. ຂ່າວໃໝ່ສຸດຂຶ້ນກ່ອນ ອັດຕະໂນມັດ. Year-month-day; the newest item is shown first automatically.
- `link` : ລິ້ງ (ບໍ່ບັງຄັບ) ເຊັ່ນ `https://...`. Optional link. `link_text_lo/en` ແມ່ນຂໍ້ຄວາມປຸ່ມ (ເວັ້ນວ່າງ = "ເບິ່ງ →"). Button text; blank = "Open →".
- `image` : ຮູບ (ບໍ່ບັງຄັບ) ອັບໂຫຼດໃສ່ໂຟລເດີ `news-images` ແລ້ວຂຽນ `news-images/ຊື່ໄຟລ໌.jpg` (ໃຊ້ຊື່ພາສາອັງກິດ ບໍ່ມີຍະຫວ່າງ). Optional photo: upload it to `news-images`, then write `news-images/filename.jpg`.
- ຖ້າໃສ່ `"sample": true` ຈະມີປ້າຍ "ຕົວຢ່າງ". ຂ່າວຈິງບໍ່ຕ້ອງໃສ່. Add `"sample": true` only to show a "Sample" label; real news does not need it.
- ຫ້າມໃຊ້ເຄື່ອງໝາຍ `"` ໃນຂໍ້ຄວາມ ໃຫ້ໃຊ້ “ ” ແທນ. Do not use a plain `"` inside text; use “ ” instead.
- ເຄື່ອງໝາຍ `,` `{` `}` `[` `]` ຕ້ອງຄົບ. ຖ້າຂ່າວບໍ່ຂຶ້ນ ໃຫ້ກວດເຄື່ອງໝາຍເຫຼົ່ານີ້. If news does not appear, check these brackets and commas.
- ເວັບສະແດງ 6 ຂ່າວລ່າສຸດ, ມີປຸ່ມ "ເບິ່ງຂ່າວທັງໝົດ". The site shows the latest 6 items with a "Show all news" button.

## ໝາຍເຫດ / Notes

- ຢ່າເກັບຂໍ້ມູນສ່ວນຕົວ (ແບບຟອມທີ່ຕື່ມແລ້ວ, ຮູບຖ່າຍ, ລາຍຊື່ນັກສຶກສາ) ໃນ repository ນີ້. Do not store personal data (completed forms, photos, student lists) in this repository.
- ໜ້າເລືອກອາຈານທີ່ປຶກສາເປັນແບບທົດລອງ ບໍ່ບັນທຶກຂໍ້ມູນຈິງ. The advisor-selection page is a prototype and does not save real data.
- ຟອນ Phetsarath OT ສະແດງສະເພາະເຄື່ອງທີ່ຕິດຕັ້ງຟອນນີ້; ເຄື່ອງອື່ນໃຊ້ Noto Sans Lao. Phetsarath OT shows only on devices that have it installed; others fall back to Noto Sans Lao.
