# ☕ ຮ້ານກາເຟຕົວອັກສອນ (Chibi Alphabet Cafe)

ເວັບແອັບເກມສອນເດັກຈັດວາງໂຕອັກສອນ **3 ພາສາ (ຢ່າງລະ 5,000 ຄຳ = 15,000 ຄຳ)**:
- **ພາສາອັງກິດ (English)** — 5,000 ຄຳ + ຄຳແປລາວ
- **ພາສາເກົາຫຼີ (Korean)** — 5,000 ຄຳ + ແຍກພະຍາງຕາມຫຼັກໄວຍາກອນ + ຄຳແປລາວ
- **ພາສາຈີນ (Chinese)** — 5,000 ຄຳ + ຕົວຈີນ (Hanzi) + ແຍກສ່ວນປະກອບຕົວອັກສອນຈີນ (Hanzi Components) + ຄຳແປລາວ

ໃຊ້ຟອນພາສາລາວ `Tiktok-Regular.ttf`, ໄອຄ່ອນກາຕູນ 2D ຊິບິ, ປັບຂະໜາດ Auto ທັງມືຖື **iOS & Android** (ແນວຕັ້ງ & ແນວນອນ), ແລະ ຫຼິ້ນ **Offline 100%** ຜ່ານ Service Worker.

## ສິ່ງທີ່ຕ້ອງກຽມກ່ອນ Run ໃນ GitHub
1. **ບັນຊີ GitHub** (ສະໝັກຟຣີໄດ້ທີ່ `https://github.com`).
2. **ໂຟນເດີ້ໂຄ້ດທັງໝົດ** ທີ່ແຕກຈາກໄຟລ໌ `.zip` ນີ້:
   - `index.html`
   - `style.css`
   - `game.js`
   - `sw.js`
   - `manifest.json`
   - `README.md`
   - `assets/home-bg.jpg`
   - `assets/board-bg.jpg`
   - `assets/Tiktok-Regular.ttf`
3. ບໍ່ຈຳເປັນຕ້ອງຕິດຕັ້ງ Node.js, Python ຫຼື Package ໃດໆເພີ່ມ — ເປັນ Pure HTML/CSS/JS ພ້ອມ Run ທັນທີ!

## ຂັ້ນຕອນການອັບຂຶ້ນ ແລະ Run ໃນ GitHub Pages
1. ເຂົ້າສູ່ລະບົບ GitHub ແລ້ວກົດ **New** (ສ້າງ Repository ໃໝ່).
2. ຕັ້ງຊື່ Repository ເຊັ່ນ `alphabet-cafe`, ເລືອກ **Public**, ແລ້ວກົດ **Create repository**.
3. ກົດ **uploading an existing file**.
4. ລາກໄຟລ໌ທັງໝົດ (`index.html`, `style.css`, `game.js`, `sw.js`, `manifest.json`, `README.md` ແລະ ໂຟນເດີ້ `assets/` ທີ່ມີຮູບ 2 ຮູບກັບຟອນ `Tiktok-Regular.ttf`) ໄປວາງ ແລ້ວກົດ **Commit changes**.
5. ເຂົ້າໄປທີ່ແຖບ **Settings → Pages** (ຢູ່ເມນູດ້ານຊ້າຍ).
6. ພາຍໃຕ້ **Build and deployment → Source** ເລືອກ **Deploy from a branch**.
7. ເລືອກ Branch: `main`, Folder: `/ (root)` ແລ້ວກົດ **Save**.
8. ລໍຖ້າປະມານ 1–2 ນາທີ ແລ້ວ Refresh ໜ້າ **Settings → Pages** ຈະເຫັນລິ້ງເວັບໄຊ:
   `https://<ຊື່ຜູ້ໃຊ້>.github.io/alphabet-cafe/`

## ວິທີຕິດຕັ້ງ ແລະ ຫຼິ້ນແບບ Offline ເທິງມືຖື
- **Android (Chrome):** ເປີດລິ້ງເວັບ 1 ຄັ້ງຕອນມີເນັດ → ກົດເມນູ `⋮` → ເລືອກ **Add to Home screen / Install app**.
- **iOS (Safari):** ເປີດລິ້ງເວັບ 1 ຄັ້ງຕອນມີເນັດ → ກົດປຸ່ມ **Share** → ເລືອກ **Add to Home Screen**.
- ຫຼັງຈາກນັ້ນ `sw.js` ຈະ Cache ໄຟລ໌ຮູບພາບ, ຟອນ ແລະ ຄຳສັບທັງໝົດໄວ້ໃນເຄື່ອງ ເພື່ອໃຫ້ເປີດຫຼິ້ນໄດ້ທຸກທີ່ແບບບໍ່ຕ້ອງໃຊ້ອິນເຕີເນັດ.
