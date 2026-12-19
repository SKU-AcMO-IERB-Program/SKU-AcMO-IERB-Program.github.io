# ຫຼັກສູດນານາຊາດ ມະຫາວິທະຍາໄລ ສະຫວັນນະເຂດ · SKU International Program website

ເວັບໄຊຂອງຫຼັກສູດນານາຊາດ ມະຫາວິທະຍາໄລ ສະຫວັນນະເຂດ ບໍລິຫານໂດຍຫ້ອງການຄຸ້ມຄອງວິຊາການ.
Website of the International Program, Savannakhet University, managed by the Academic Management Office.

## ໂຄງສ້າງ / Structure

- `index.html` : ເວັບທັງໝົດຢູ່ໃນໄຟລ໌ດຽວ (ລາວ / English) ບໍ່ຕ້ອງຕິດຕັ້ງຫຍັງ. The whole site in a single file; no build step.
- `.nojekyll` : ບອກ GitHub Pages ໃຫ້ສະແດງໄຟລ໌ຕາມທີ່ມີ. Tells GitHub Pages to serve the file as it is.

## ວິທີເປີດເວັບ / How to publish (GitHub Pages)

1. ອັບໂຫຼດໄຟລ໌ທັງສອງເຂົ້າ repository (Add file → Upload files). Upload both files to the repository.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
3. ລໍຖ້າ 1–2 ນາທີ ແລ້ວເປີດລິ້ງ `https://<username>.github.io/<repository>/`. Wait 1–2 minutes, then open the link above.

## ວິທີອັບເດດ / How to update

ອັບໂຫຼດ `index.html` ຊື່ເດີມທັບໄຟລ໌ເກົ່າ ແລ້ວກົດ Commit changes. Upload a new `index.html` with the same name and commit.

## ໝາຍເຫດ / Notes

- ຢ່າເກັບຂໍ້ມູນສ່ວນຕົວ (ແບບຟອມທີ່ຕື່ມແລ້ວ, ຮູບຖ່າຍ, ລາຍຊື່ນັກສຶກສາ) ໃນ repository ນີ້. Do not store personal data (completed forms, photos, student lists) in this repository.
- ໜ້າເລືອກອາຈານທີ່ປຶກສາເປັນແບບທົດລອງ ບໍ່ບັນທຶກຂໍ້ມູນຈິງ. The advisor-selection page is a prototype and does not save real data.
- ຟອນ Phetsarath OT ສະແດງສະເພາະເຄື່ອງທີ່ຕິດຕັ້ງຟອນນີ້; ເຄື່ອງອື່ນໃຊ້ Noto Sans Lao. Phetsarath OT shows only on devices that have it installed; others fall back to Noto Sans Lao.
