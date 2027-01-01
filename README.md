# Isi Report

**English** (below) · [Bahasa Melayu](#bahasa-melayu)

An app for filling in any form in your own handwriting. Upload the blank form once, mark the places to fill in, then fill in reports on your phone or laptop and download them as PDF.

This guide is for version **v8**. The app opens in English. Tap **BM** at the top of the home screen to switch to Malay, and **EN** to switch back.

## Contents

1. [Quick start](#1-quick-start)
2. [Install and update](#2-install-and-update)
3. [Home screen](#3-home-screen)
4. [Make a template](#4-make-a-template)
5. [Design: mark where to write](#5-design-mark-where-to-write)
6. [Field settings](#6-field-settings)
7. [Option sets: circle or tick](#7-option-sets-circle-or-tick)
8. [Forms with several columns or units](#8-forms-with-several-columns-or-units)
9. [Fill in a report](#9-fill-in-a-report)
10. [Signatures](#10-signatures)
11. [Export to PDF](#11-export-to-pdf)
12. [Handwriting and language](#12-handwriting-and-language)
13. [Backup and changing devices](#13-backup-and-changing-devices)
14. [Common problems](#14-common-problems)
15. [Files in the repository](#15-files-in-the-repository)

## Terms

| Term | Meaning |
|---|---|
| **Template** | The blank form with all its fill-in places marked. You make it once. |
| **Field** | One place to fill in, such as Location, Date or one Normal/Abnormal row. |
| **Report** | One filled-in form. A template can have many reports. |
| **Unit** | One piece of equipment in a report, for forms with repeated columns. |

## 1. Quick start

1. Tap **New template from PDF** and choose the blank form.
2. On the Design screen, choose the **Box** tool and drag over each blank space. Give each field a name and type.
3. For printed choices such as Normal/Abnormal, tap **Auto circles…**, then **Find & create**. If nothing is found, use the **Circle** tool.
4. Tap **Sample** to check where the writing lands.
5. Tap **Reports** at the top right, then **New report**.
6. Fill it in, check the **Preview** at the bottom, and tap **Download PDF**.

## 2. Install and update

### Install on a phone (Chrome on Android)

1. Open this app's GitHub Pages link.
2. Tap the **⋮** menu, then **Install app** or **Add to Home screen**.
3. Open the app from the **Isi Report** icon.

### Install on a laptop

Open the same link in Chrome or Edge, then click the install icon in the address bar. You can also use the app in the browser without installing it.

After it has been opened once with internet, the app works **offline**.

### Update the app

1. Replace the changed files in the GitHub repository. Every release needs a new version number in `sw.js` (for example `isireport-v8` becomes `isireport-v9`).
2. Wait a minute or two, then open the app with internet.
3. Close the app and open it again. The new version appears.

Templates and reports are kept when you update. Do not **clear site data** or uninstall the app before making a backup.

## 3. Home screen

| Button | What it does |
|---|---|
| Template name | Opens that template's report list. The number of pages, fields and reports is shown under the name. |
| **New template from PDF** | Starts a template from a PDF file |
| **New template from photo** | Starts a template from photos or scans |
| **Import template** | Opens a template `.json` file |
| **Back up all data** | Saves all templates, reports, saved signatures and handwriting settings in one file |
| **Open backup** | Loads the data from a backup file |
| **BM** / **EN** (top right) | Changes the language |
| **Handwriting** (top right) | Handwriting, signature and language settings |
| **‹** (top left) | Goes up one level, like a folder: from a report or Design to the template's report list, then to the home screen. From **Handwriting** it returns to the screen you opened it from. The phone's back button does the same. |

Buttons that delete something change to **Tap again**. Tap once more to confirm. In a dialog, **Cancel** or **Close** leaves without going ahead.

## 4. Make a template

**From a PDF.** This is the sharpest, and the app can read the printed text. All pages are added at once.

**From photos.** You can choose several images at once, and each one becomes a page. Take the photo upright and flat, at least 300 pixels wide. To add pages later, use **Add page** at the bottom of the Design panel. This button is only on photo templates.

**Import template.** Opens a file made with **Export template**. It always makes a new template, so existing ones are never overwritten.

> A scanned PDF is the same as a photo: it has no text to read. **Auto circles** and **Word** do not work on it, but **Box** and **Circle** do.

## 5. Design: mark where to write

Open a template, then tap **Design** at the top right. Every change is saved automatically.

### Tools

| Tool | How to use it |
|---|---|
| **Select** | Tap a field to select it. Drag to move it. Drag the bottom-right corner to resize it. Tap an empty area to deselect. |
| **Box** | Drag over a blank space to make a new field. It starts as a Text field. |
| **Word** | Tap a printed word to make it an option. Tap more words to add options to the same field. Needs a PDF with text. |
| **Circle** | Mark an option set yourself, with circles or ticks. See [section 7](#7-option-sets-circle-or-tick). |
| **Signature** | Drag where a signature should go to make a signature field. See [section 10](#10-signatures). |
| **Auto circles…** | Finds and marks all sets of choices automatically. See [section 7](#7-option-sets-circle-or-tick). |

With the **Word** tool, to start a new field after finishing one set, switch to **Select**, tap an empty area, then go back to **Word**.

### View

| Button | What it does |
|---|---|
| **‹** and **›** | Change page |
| **−** and **+** | Zoom out and in |
| **⤢** | Fit the form to the screen width |
| **Sample** | Shows sample writing in every field, to check size and position |
| **Reports** (top right) | Goes to the template's report list |

On a phone, use two fingers to pan and zoom. On a laptop, use Ctrl + mouse wheel to zoom.

### Undo and redo

The **↶** (Undo) and **↷** (Redo) buttons are at the top right of the Design screen and of every report.

- **Undo** takes back the last change: moving, resizing, deleting, copying, renaming, or changing a setting. Tap again to go further back, up to 50 steps.
- **Redo** puts back what you just undid.
- Text typed without a pause in one box counts as one step.
- In a report, Undo also takes back **⋯**, a deleted unit and a signature.
- On a laptop, Ctrl+Z is Undo and Ctrl+Y or Ctrl+Shift+Z is Redo.

The steps are forgotten when you leave the screen. Deleting a whole report or template, and adding a page, cannot be undone.

### Field panel

The panel on the right (laptop) or below the form (phone) shows the selected field's settings and a list of the fields on that page. Tap a name in the list to jump to it.

- **Move ↑ ↓ ← →** and **Width/Height − +** make small adjustments (0.5 pt per tap; options change size by 1 pt).
- **Duplicate** makes a copy below the original. Give the copy a new name.
- **Copy to columns…** copies the field to the next columns. See [section 8](#8-forms-with-several-columns-or-units).
- **Delete field** needs two taps.
- Change the **Template name** at the bottom of the panel.

### Keyboard (laptop)

| Key | What it does |
|---|---|
| Arrow keys | Move the field |
| Shift + arrow keys | Change the width or height |
| Delete or Backspace | Deletes the field **immediately, without asking**. Use Undo to get it back. |
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |
| Esc | Deselect |

## 6. Field settings

### Field types

| Type | Use |
|---|---|
| **Text** | Text that reaches the edge of the box continues on a new line inside the box. If the box has no room for another line, the writing gets smaller. |
| **Number** | Same as Text, with a number keypad on the phone |
| **Date** | Pick from a calendar. Formats: `1/12/2026`, `01/12/2026`, `01/12/26` or `1 Dec 2026` |
| **Time** | Formats: `15:00` or `3:00pm` |
| **Long text** | Several lines from the top of the box, such as Remarks, with adjustable line spacing. The writing gets smaller when the box is full. Text that still does not fit at the smallest size is **not written**, so check the Preview. |
| **Option set** | Circles or ticks one of the printed options |
| **Tick ✓** | A single tick, on or off. To tick one of several options, use Option set. |
| **Signature** | Your own signature or someone else's |

### Other settings

| Setting | What it does |
|---|---|
| **Field name** | The label you see when filling in a report. Fields with the **same name** are filled in once and appear everywhere, such as Location on every page. Make sure they have the same type. |
| **Scope** | **Once per report** for general details, or **Per unit (column)** for data about each piece of equipment |
| **Shared by all reports** | One value for every report of that template, such as a company name. Changing it in one report changes them all, including old ones. The default value is not used for these fields; fill it in once in any report. |
| **Writing size (pt)** | Leave empty for automatic size |
| **Align** | Left, Centre or Right |
| **Line spacing (pt)** | For Long text. Match it to the lines on the form. |
| **Ink colour** | Blue or Black |
| **Print the signature date** | For Signature. Prints the date inside the signature box, below or to the right of the signature. |
| **Date comes from** | For Date. Fills in the date of a signature automatically. See [section 10](#10-signatures). |
| **Default value** | Filled in automatically in every new report. For Date type `2026-12-01`, for Time type `15:00`. |

> **Important:** settle field names and option names **before** you start filling in reports. If you change them later, the old answers stop showing. Change the name back to see them again.

## 7. Option sets: circle or tick

An option set is a group of printed choices, such as Normal/Abnormal or Yes/No. Each set can be marked with a **Circle** around the option or with a **Tick ✓**.

### Method 1: Auto circles

1. Tap **Auto circles…**
2. Type the option words separated by `/`, for example `Normal / Abnormal`. Use the printed order from left to right.
3. Choose **This page** or **All pages**.
4. Under **Mark with**, choose **Circle** or **Tick ✓**, then tap **Find & create**.

The app marks every matching row, takes the name from the text on the left, and sorts repeated sets into columns. The first option becomes the default value, unless it is `-`. Check the names before you start filling in.

If nothing matches, the app opens the Circle tool with the same set.

### Method 2: Circle by hand

This works on any form, including scans and photos.

1. Choose the **Circle** tool.
2. Type the option set, or tap a ready-made one: `-/Yes/No`, `Normal/Abnormal`, `Yes/No/N/A`. `N/A` counts as one option.
3. Under **Mark with**, choose **Circle** or **Tick ✓**. Set the **Default value** and **Scope** if needed.
4. Choose how to mark:
   - **One drag:** drag from the first option to the last. The app splits it into one mark per option.
   - **One by one:** drag one area for each option, in the order shown. For ticks, drag exactly where the tick should go. Use this when the options are far apart or not on one line. **Cancel this set** starts over.
5. For the next rows, **tap once on the centre of the first option**. The same set is placed there.

### Swap between circle and tick

This also works on sets that are already in a template, and reports you have filled in keep their answers.

1. In Design, use **Select** and tap the set.
2. In the panel, under **Mark with**, tap **Circle** or **Tick ✓**.
3. To change others at the same time, tap **Use for same options** (every set with the same option names, on all pages) or **Use for all sets**. The number in brackets shows how many sets that covers.

If the form has a printed ☐ next to each option, the tick goes in the ☐. Otherwise it goes on the word. A scan or photo has no text to read, so drag the ticks to the right place yourself. The app remembers the circle and tick positions separately, so you can swap back.

The size of the tick follows the height of its box.

### Adjust the spacing

Select a set, then use **Space between options (pt)**:

- **−** and **+** change the space by 0.5 pt, or type a number. The first option stays where it is and the others move.
- **Same spacing for same options** gives the same space to every set that has the same option names and the same mark.

This moves only the marks, not the words printed on the form.

### Adjust one option

Select an option set, then in the panel:

- **◎** picks one mark. Drag it to move it, or pull its bottom-right corner to resize it.
- **This option** or **All options** decides whether one option or the whole set changes.
- **+ Add option** adds an option, and **Remove** takes one away.
- You can retype an option's name in the box next to it.

## 8. Forms with several columns or units

Use this for forms with one column for each piece of equipment.

1. Mark all the fields for the first piece of equipment. Set their **Scope** to **Column 1**.
2. Tap **Copy all column 1 fields to other columns…** for a whole page, or **Copy to columns…** for one field.
3. Enter the **Number of columns** (including column 1) and the **Column spacing (pt)**, then **Copy**.
4. Check with **Sample**. Fields that already exist in a column are not copied twice.

The spacing is the distance from column 1 to column 2. As a guide, 1 cm is about 28.3 pt. If Auto circles finds several columns, the spacing is filled in for you.

A report can have more units than the form has columns. For example, a 2-column form with 3 units becomes 2 form sets: units 1 and 2 on the first, unit 3 on the second.

## 9. Fill in a report

Open a template and tap **New report**. A new report starts with the default values, and everything you enter is saved automatically.

- **Report title** becomes the PDF file name, so use something clear such as the location or asset tag.
- **Page tabs:** a form with several pages has one tab per page, and only that page's items are shown. The number on each tab is how many items are not filled in yet, and ✓ means all are filled in. An item that is on several pages is asked once, on the first page it appears on. The buttons at the bottom go to the previous or next page.
- **One item per line:** the name is on the left and the answer on the right. A wide screen shows two items side by side.
- **Two options**, such as Yes/No, are a toggle. Tap to move to the second option, then blank, then the first again. Green is the first option, red is the second and grey **–** is blank.
- **Three or more options**, such as Low/Med/High, are buttons. Tap the answer, or **–** for blank.
- **Units:** tap **+ Add unit** or **Delete unit** (two taps).
- **Option sets for each unit** are shown as a table. Tap a cell to move to the next option, then blank, then round again.
- **⋯** above a column sets **every item** for that unit. Each tap moves to the next step:
  1. first tap: all set to the first option, such as Normal
  2. second tap: all cleared
  3. third tap: all set to their default values (skipped when these are the same as the first option)

  It replaces choices you have already made, so use it before changing single items. After you change a single item, the next tap starts from step 1 again.
- **Blank** or **–** means nothing is marked. If the form has a printed `-` option, that is separate and it does get marked.
- **Preview** shows the page you are filling in as it will look in the PDF. The PDF always has every page.
- **New variation** changes the letter shapes for a different look. It applies to all reports.

| Button | What it does |
|---|---|
| **Mark as done** | Changes the status from Draft to Done. You can still edit the report; tap again to return to Draft. |
| **Download PDF** | Saves this report as a PDF |
| **Duplicate report** | Copies all the answers to a new Draft report. Signatures made in the report are not copied. |
| **Delete report** | Two taps. This cannot be undone. |

### Report list

- **Search reports…** searches by title. The newest report is at the top.
- The **Done** or **Draft** label shows the status.
- For templates with units, a red label such as **2 Abnormal** shows how many items have the second option.
- **Delete** at the bottom deletes the **template and all its reports**. It needs two taps and cannot be undone.

## 10. Signatures

### Add a signature field to the form

In Design, choose the **Signature** tool and drag where the signature should go. Then set **Who signs**:

- **Signed in each report**: you pick or draw a signature in every report. Use this for most forms.
- **Me (saved signature)**: your own signature appears in every report automatically.

### Save signatures to use again

1. On the home screen, tap **Handwriting**.
2. Under **Saved signatures**, tap **+ Add signature**.
3. Sign in the box, or tap **Or upload a signature photo**. Use a photo on white paper; the paper background is removed automatically.
4. Type a **Name**, then tap **Confirm**. **Clear** empties the box, and **Cancel** leaves.

You can save as many as you need. Change a name by typing over it. **Sign again** replaces a signature, and **Remove** deletes it (two taps). Reports that already used it keep their copy.

**My signature**, on the same screen, is your own. It is used for fields set to **Me**, and you can also pick it in any report. If you change it, old reports with a **Me** field also change the next time you download them.

### Sign a report

1. Open the report and tap **Sign here**.
2. Check the **Date of signature**. It starts as today.
3. Tap a signature under **Use a saved signature**, or sign in the box and tap **Confirm**.

To keep a new signature, tick **Save to use again** and type a name before you confirm. For one that is already in the report, tap the **Save to use again** button next to it. **Sign again** replaces the signature in this report, and **Remove** deletes it.

### Change the date

Under each signature in the report is **Date of signature**. Pick another date at any time, or clear it to print no date. For a **Me** field, it starts as the day the report was made.

To print the date on the form, set one of these in Design:

- **The form has its own Date line:** select that Date field and set **Date comes from** to the signature. It then follows the signature's date and no longer has its own box in the report.
- **The form has no Date line:** select the Signature field and set **Print the signature date** to **Below the signature** or **Right of the signature**.

Save and use another person's signature only with their permission.

## 11. Export to PDF

**One report:** open it and tap **Download PDF**.

**Several reports:**

1. In the report list, tap **Export PDF…**
2. Tick the reports you want. Done reports are already ticked. **Done**, **All** and **Clear** select quickly.
3. Choose **One combined PDF** or **ZIP · one PDF per report**.
4. Tap **Export**. The file goes to your Downloads folder.

For PDF templates, the original form stays sharp because the writing is added on top of it.

## 12. Handwriting and language

Tap **Handwriting** on the home screen. These settings apply to all templates and reports, including old ones.

| Setting | What it does |
|---|---|
| **Language** | EN or BM |
| **My signature** and **Saved signatures** | See [section 10](#10-signatures) |
| **Test handwriting** | Type anything to see how it looks |
| **Writing size** | 70% to 140% |
| **Hand-drawn effect** | 0 is neat, 2 is the most uneven |
| **Pen thickness** | 0 to 4 |
| **Letters from your sheets** | Tap a letter that looks wrong until it is red, and the app uses another version of it. If every version is red, the letter is still used. |

Characters missing from the letter set, such as `<`, `>` and `µ`, are left blank.

## 13. Backup and changing devices

All data is stored **only on that device, in that browser**. Data on your phone does not appear on your laptop by itself, and there is no copy on the internet.

| File | Contents |
|---|---|
| **Back up all data** | All templates and reports, **My signature**, **Saved signatures** and the handwriting settings |
| **Export template** | One template without its reports, good for sharing. Values of "Shared by all reports" fields are included. |

### Move to another device

1. Old device: tap **Back up all data** and save the `.json` file.
2. Send the file to the new device.
3. New device: tap **Open backup** and choose the file.

If the new device already has its own **My signature**, it is kept and the one in the backup is not used. The same goes for handwriting settings you have changed there. Saved signatures from the backup are added to the ones already there. Backups made with v2 can still be opened, but they contain no saved signature.

> Opening a backup on a device that still has the data creates **duplicate templates**. Existing reports are not overwritten. It is not a way to sync two devices.

A backup file contains all your saved signatures. Keep it private, and do not put it in a public GitHub repository.

## 14. Common problems

| Problem | Solution |
|---|---|
| `Failed to fetch dynamically imported module … lib/pdf.min.mjs` | The `lib` folder is missing from the repository. Drag the `lib` folder itself onto GitHub's upload page, so the file names start with `lib/`. |
| Auto circles finds nothing | The form may be a scan, or the spelling differs from the print. Use the **Circle** tool. |
| The Word tool says "no words found" | Tap right on a coloured word. If nothing is coloured, the page has no text; use **Circle**. |
| "Drag the first set first." | Drag one set first. A single tap is only for the rows after it. |
| Old answers disappear after changing the Design | A field or option was renamed. Change it back to the original name. |
| Writing is too small | The box is too small for the text. Make the box wider or taller, or shorten the text. |
| Remarks are cut off | Make the box taller, or reduce the **Writing size** or **Line spacing**. |
| The signature date does not appear on the form | In Design, set **Print the signature date** or **Date comes from**. See [section 10](#10-signatures). |
| My signature does not appear | Save it in **Handwriting** first, and make sure the field is set to **Me**. |
| "This is not an Isi Report backup file." | You chose a different file. Open template files with **Import template**, and backups with **Open backup**. |
| A tick lands in the wrong place | The form's ☐ could not be read. In Design, select the set and drag each tick, then check with **Sample**. |
| The app is still the old version | Open it with internet, close it, then open it again. Check that the version number in `sw.js` was raised. |

## 15. Files in the repository

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Makes the app work offline; the version number is here |
| `manifest.json` | Install details |
| `icon-192.png`, `icon-512.png` | App icons |
| `lib/` | pdf.js (Apache-2.0) to read PDFs and pdf-lib (MIT) to create them. Keep the folder structure as it is. |

Put this app in its own folder or repository, separate from other apps.

---

# Bahasa Melayu

[English](#isi-report) · **Bahasa Melayu**

App untuk isi apa-apa borang guna tulisan tangan sendiri. Upload borang kosong sekali, tandakan tempat yang perlu diisi, kemudian isi report di telefon atau laptop dan muat turun sebagai PDF.

Panduan ini untuk versi **v8**. App dibuka dalam Bahasa Inggeris. Tekan **BM** di atas skrin utama untuk tukar ke Bahasa Melayu, dan **EN** untuk kembali. Nama butang di bawah ikut paparan Bahasa Melayu.

## Kandungan

1. [Mula cepat](#1-mula-cepat)
2. [Install dan kemas kini](#2-install-dan-kemas-kini)
3. [Skrin utama](#3-skrin-utama)
4. [Buat template](#4-buat-template)
5. [Reka: tandakan tempat isian](#5-reka-tandakan-tempat-isian)
6. [Tetapan medan](#6-tetapan-medan)
7. [Set pilihan: bulatan atau ✓](#7-set-pilihan-bulatan-atau-)
8. [Borang dengan beberapa lajur atau unit](#8-borang-dengan-beberapa-lajur-atau-unit)
9. [Isi report](#9-isi-report)
10. [Tandatangan](#10-tandatangan)
11. [Export PDF](#11-export-pdf)
12. [Tulisan dan bahasa](#12-tulisan-dan-bahasa)
13. [Sandaran dan tukar peranti](#13-sandaran-dan-tukar-peranti)
14. [Masalah biasa](#14-masalah-biasa)
15. [Fail dalam repository](#15-fail-dalam-repository)

## Istilah

| Istilah | Maksud |
|---|---|
| **Template** | Borang kosong bersama semua tempat isian yang sudah ditanda. Buat sekali sahaja. |
| **Medan** | Satu tempat isian pada borang, contohnya Location, Date atau satu baris Normal/Abnormal. |
| **Report** | Satu borang yang diisi. Satu template boleh ada banyak report. |
| **Unit** | Satu peralatan dalam report, untuk borang yang ada lajur berulang. |

## 1. Mula cepat

1. Tekan **Template baru dari PDF** dan pilih borang kosong.
2. Dalam skrin Reka, pilih alat **Petak** dan seret atas setiap ruang kosong. Beri nama dan jenis medan.
3. Untuk pilihan bercetak seperti Normal/Abnormal, tekan **Auto bulatan…**, kemudian **Cari & cipta**. Kalau tiada yang dijumpai, guna alat **Bulatan**.
4. Tekan **Contoh** untuk semak kedudukan tulisan.
5. Tekan **Report** di penjuru kanan atas, kemudian **Report baru**.
6. Isi, semak **Pratonton** di bawah, dan tekan **Muat turun PDF**.

## 2. Install dan kemas kini

### Install di telefon (Chrome Android)

1. Buka link GitHub Pages app ini.
2. Tekan menu **⋮**, kemudian **Install app** atau **Add to Home screen**.
3. Buka app dari ikon **Isi Report**.

### Install di laptop

Buka link yang sama di Chrome atau Edge, kemudian tekan ikon install di bar alamat. App juga boleh terus diguna dalam browser tanpa install.

Selepas dibuka sekali dengan internet, app berfungsi **tanpa internet**.

### Kemas kini app

1. Ganti fail baru dalam repository GitHub. Setiap versi baru perlu nombor versi baru dalam `sw.js` (contoh `isireport-v8` jadi `isireport-v9`).
2. Tunggu seminit dua, kemudian buka app dengan internet.
3. Tutup app dan buka sekali lagi. Versi baru akan dipaparkan.

Template dan report kekal selepas kemas kini. Jangan **clear site data** atau uninstall app sebelum buat sandaran.

## 3. Skrin utama

| Butang | Fungsi |
|---|---|
| Nama template | Buka senarai report template itu. Di bawah nama ada bilangan muka, medan dan report. |
| **Template baru dari PDF** | Mulakan template dari fail PDF |
| **Template baru dari gambar** | Mulakan template dari foto atau scan |
| **Import template** | Buka fail template `.json` |
| **Sandaran semua data** | Simpan semua template, report, tandatangan tersimpan dan tetapan tulisan dalam satu fail |
| **Buka sandaran** | Masukkan semula data dari fail sandaran |
| **BM** / **EN** (atas kanan) | Tukar bahasa |
| **Tulisan** (atas kanan) | Tetapan tulisan tangan, tandatangan dan bahasa |
| **‹** (atas kiri) | Naik satu tahap, macam folder: dari report atau Reka ke senarai report template itu, kemudian ke skrin utama. Dari **Tulisan**, ia kembali ke skrin tempat ia dibuka. Butang back telefon juga begitu. |

Butang yang memadam akan bertukar jadi **Tekan lagi**. Tekan sekali lagi untuk sahkan. Dalam kotak dialog, **Batal** atau **Tutup** keluar tanpa meneruskan.

## 4. Buat template

**Dari PDF.** Paling tajam, dan app boleh baca teks bercetak. Semua muka surat dimasukkan sekali.

**Dari gambar.** Boleh pilih beberapa gambar sekali gus, setiap gambar jadi satu muka. Ambil gambar tegak dan rata, dan lebarnya sekurang-kurangnya 300 piksel. Untuk tambah muka kemudian, guna **Tambah muka** di bawah panel Reka. Butang ini hanya ada pada template gambar.

**Import template.** Buka fail yang dibuat dengan **Export template**. Hasilnya sentiasa template baru, jadi template sedia ada tidak ditimpa.

> PDF hasil scan sama seperti gambar: tiada teks untuk dibaca. **Auto bulatan** dan **Perkataan** tidak berfungsi padanya, tetapi **Petak** dan **Bulatan** boleh.

## 5. Reka: tandakan tempat isian

Buka template, kemudian tekan **Reka** di atas kanan. Setiap perubahan disimpan sendiri.

### Alat

| Alat | Cara guna |
|---|---|
| **Pilih** | Tekan medan untuk memilihnya. Seret untuk gerakkan. Seret penjuru kanan bawah untuk ubah saiz. Tekan ruang kosong untuk lepaskan pilihan. |
| **Petak** | Seret atas ruang kosong untuk buat medan baru. Medan bermula sebagai jenis Teks. |
| **Perkataan** | Tekan satu perkataan bercetak untuk jadikannya pilihan. Tekan perkataan lain untuk tambah pilihan pada medan yang sama. Perlu PDF yang ada teks. |
| **Bulatan** | Tandakan sendiri set pilihan, dengan bulatan atau ✓. Lihat [bahagian 7](#7-set-pilihan-bulatan-atau-). |
| **Tandatangan** | Seret di tempat tandatangan patut diletak untuk buat medan tandatangan. Lihat [bahagian 10](#10-tandatangan). |
| **Auto bulatan…** | Cari dan tandakan semua set pilihan secara automatik. Lihat [bahagian 7](#7-set-pilihan-bulatan-atau-). |

Dengan alat **Perkataan**, untuk mula medan yang baru selepas satu set siap, tukar ke **Pilih**, tekan ruang kosong, kemudian kembali ke **Perkataan**.

### Paparan

| Butang | Fungsi |
|---|---|
| **‹** dan **›** | Tukar muka surat |
| **−** dan **+** | Zum keluar dan masuk |
| **⤢** | Muatkan lebar borang pada skrin |
| **Contoh** | Tunjuk tulisan contoh dalam semua medan, untuk semak saiz dan kedudukan |
| **Report** (atas kanan) | Pergi ke senarai report template itu |

Di telefon, guna dua jari untuk gerak dan zum. Di laptop, guna Ctrl + roda tetikus untuk zum.

### Undur dan buat semula

Butang **↶** (Undur) dan **↷** (Buat semula) ada di atas kanan skrin Reka dan setiap report.

- **Undur** membatalkan perubahan terakhir: gerak, ubah saiz, padam, salin, tukar nama atau tukar tetapan. Tekan lagi untuk undur lebih jauh, sehingga 50 langkah.
- **Buat semula** mengembalikan apa yang baru diundur.
- Teks yang ditaip tanpa henti dalam satu kotak dikira satu langkah.
- Dalam report, Undur juga membatalkan **⋯**, unit yang dipadam dan tandatangan.
- Di laptop, Ctrl+Z untuk Undur, dan Ctrl+Y atau Ctrl+Shift+Z untuk Buat semula.

Langkah-langkah ini hilang apabila skrin itu ditinggalkan. Memadam seluruh report atau template, dan menambah muka, tidak boleh diundur.

### Panel medan

Panel di kanan (laptop) atau di bawah borang (telefon) memaparkan tetapan medan yang dipilih dan senarai medan muka itu. Tekan nama dalam senarai untuk terus ke medan tersebut.

- **Gerak ↑ ↓ ← →** dan **Lebar/Tinggi − +** untuk laraskan sedikit demi sedikit (0.5 pt setiap tekan; saiz pilihan berubah 1 pt).
- **Duplikat** buat salinan di bawah medan asal. Beri nama baru pada salinan.
- **Salin ke lajur…** salin medan ke lajur sebelah. Lihat [bahagian 8](#8-borang-dengan-beberapa-lajur-atau-unit).
- **Padam medan** perlu ditekan dua kali.
- **Nama template** ditukar di bahagian bawah panel.

### Papan kekunci (laptop)

| Kekunci | Fungsi |
|---|---|
| Anak panah | Gerakkan medan |
| Shift + anak panah | Ubah lebar atau tinggi |
| Delete atau Backspace | Padam medan **terus tanpa tanya**. Guna Undur untuk dapatkannya semula. |
| Ctrl+Z | Undur |
| Ctrl+Y atau Ctrl+Shift+Z | Buat semula |
| Esc | Lepaskan pilihan |

## 6. Tetapan medan

### Jenis medan

| Jenis | Kegunaan |
|---|---|
| **Teks** | Teks yang sampai ke hujung petak bersambung ke baris baru dalam petak. Kalau petak tiada ruang untuk baris lain, tulisan dikecilkan. |
| **Nombor** | Sama seperti Teks, dengan papan kekunci nombor di telefon |
| **Tarikh** | Pilih dari kalendar. Format: `1/12/2026`, `01/12/2026`, `01/12/26` atau `1 Dec 2026` |
| **Masa** | Format: `15:00` atau `3:00pm` |
| **Teks panjang** | Beberapa baris dari atas petak, contohnya Remarks, dengan jarak baris yang boleh dilaras. Tulisan dikecilkan bila petak penuh. Teks yang masih tidak muat pada saiz paling kecil **tidak ditulis**, jadi semak Pratonton. |
| **Set pilihan** | Bulatkan atau tandakan ✓ satu pilihan yang bercetak |
| **Tanda ✓** | Satu tanda ✓ sahaja, ada atau tiada. Untuk tanda ✓ pada satu daripada beberapa pilihan, guna Set pilihan. |
| **Tandatangan** | Tandatangan sendiri atau orang lain |

### Tetapan lain

| Tetapan | Fungsi |
|---|---|
| **Nama medan** | Label semasa isi report. Medan yang **sama nama** diisi sekali dan muncul di semua tempatnya, contohnya Location di setiap muka. Pastikan jenisnya sama. |
| **Bahagian** | **Sekali setiap report** untuk maklumat umum, atau **Setiap unit (lajur)** untuk data setiap peralatan |
| **Kongsi dengan semua report** | Satu nilai untuk semua report template itu, contohnya nama syarikat. Menukarnya dalam satu report akan menukar semua report, termasuk yang lama. Nilai lalai tidak dipakai untuk medan ini; isi sekali dalam mana-mana report. |
| **Saiz tulisan (pt)** | Biar kosong untuk saiz automatik |
| **Jajaran** | Kiri, Tengah atau Kanan |
| **Jarak baris (pt)** | Untuk Teks panjang. Padankan dengan garisan pada borang. |
| **Warna dakwat** | Biru atau Hitam |
| **Cetak tarikh tandatangan** | Untuk Tandatangan. Cetak tarikh dalam petak tandatangan, di bawah atau di kanan tandatangan. |
| **Tarikh diambil dari** | Untuk Tarikh. Isi tarikh tandatangan secara automatik. Lihat [bahagian 10](#10-tandatangan). |
| **Nilai lalai** | Diisi sendiri dalam setiap report baru. Untuk Tarikh taip `2026-12-01`, untuk Masa taip `15:00`. |

> **Penting:** tetapkan nama medan dan nama pilihan **sebelum** mula isi report. Kalau ditukar kemudian, isian dalam report lama tidak lagi muncul. Tukar semula kepada nama asal untuk dapatkannya kembali.

## 7. Set pilihan: bulatan atau ✓

Set pilihan ialah sekumpulan pilihan bercetak, contohnya Normal/Abnormal atau Yes/No. Setiap set boleh ditanda dengan **Bulatkan** (bulatan pada pilihan) atau **Tanda ✓**.

### Cara 1: Auto bulatan

1. Tekan **Auto bulatan…**
2. Taip perkataan pilihan dipisah dengan `/`, contohnya `Normal / Abnormal`. Ikut susunan bercetak dari kiri ke kanan.
3. Pilih **Muka ini** atau **Semua muka**.
4. Di **Tanda guna**, pilih **Bulatkan** atau **Tanda ✓**, kemudian tekan **Cari & cipta**.

App menandakan setiap baris yang sepadan, mengambil nama dari teks di kiri baris, dan mengasingkan lajur sendiri kalau set yang sama berulang ke kanan. Pilihan pertama jadi nilai lalai, kecuali kalau ia `-`. Semak nama yang diberi sebelum mula isi.

Kalau tiada padanan, app terus membuka alat Bulatan dengan set yang sama.

### Cara 2: Bulatan manual

Boleh diguna pada semua borang, termasuk scan dan gambar.

1. Pilih alat **Bulatan**.
2. Taip set pilihan, atau tekan set siap: `-/Yes/No`, `Normal/Abnormal`, `Yes/No/N/A`. `N/A` dikira satu pilihan.
3. Di **Tanda guna**, pilih **Bulatkan** atau **Tanda ✓**. Tetapkan **Nilai lalai** dan **Bahagian** jika perlu.
4. Pilih cara tanda:
   - **Sekali seret:** seret dari pilihan pertama hingga pilihan terakhir. App membahagikannya jadi satu tanda setiap pilihan.
   - **Satu-satu:** seret satu kawasan untuk setiap pilihan, ikut giliran yang dipaparkan. Untuk ✓, seret tepat di tempat ✓ itu patut diletak. Sesuai kalau pilihan bercetak jauh atau tidak sebaris. **Batal set ini** untuk mula semula.
5. Untuk baris seterusnya, **tekan sekali di tengah pilihan pertama**. Set yang sama diletak di situ.

### Tukar antara bulatan dan ✓

Ini boleh dibuat juga pada set yang sudah ada dalam template, dan jawapan dalam report yang sudah diisi kekal.

1. Dalam Reka, guna **Pilih** dan tekan set itu.
2. Dalam panel, di **Tanda guna**, tekan **Bulatkan** atau **Tanda ✓**.
3. Untuk tukar yang lain sekali gus, tekan **Guna untuk pilihan yang sama** (semua set yang nama pilihannya sama, di semua muka) atau **Guna untuk semua set**. Nombor dalam kurungan menunjukkan berapa set yang terlibat.

Kalau borang ada kotak ☐ bercetak di sebelah setiap pilihan, ✓ diletak dalam ☐. Kalau tiada, ia diletak atas perkataan. Scan atau gambar tiada teks untuk dibaca, jadi seret sendiri ✓ ke tempat yang betul. App ingat kedudukan bulatan dan ✓ secara berasingan, jadi boleh ditukar semula.

Saiz ✓ ikut tinggi petaknya.

### Laraskan jarak

Pilih satu set, kemudian guna **Jarak antara pilihan (pt)**:

- **−** dan **+** menukar jarak 0.5 pt, atau taip nombor. Pilihan pertama kekal di tempatnya dan yang lain bergerak.
- **Jarak sama untuk pilihan yang sama** memberi jarak yang sama kepada semua set yang nama pilihan dan jenis tandanya sama.

Ini menggerakkan tanda sahaja, bukan perkataan yang bercetak pada borang.

### Laraskan satu pilihan

Pilih medan set pilihan, kemudian dalam panel:

- **◎** pilih satu tanda. Seret untuk gerak, atau tarik penjuru kanan bawah untuk ubah saiz.
- **Pilihan ini** atau **Semua pilihan** menentukan sama ada satu pilihan atau seluruh set yang bergerak.
- **+ Tambah pilihan** tambah satu pilihan, dan **Buang** membuangnya.
- Nama pilihan boleh ditaip semula di kotak sebelahnya.

## 8. Borang dengan beberapa lajur atau unit

Guna ini untuk borang yang ada satu lajur bagi setiap peralatan.

1. Tandakan semua medan untuk peralatan pertama. Tetapkan **Bahagian** kepada **Lajur 1**.
2. Tekan **Salin semua medan lajur 1 ke lajur lain…** untuk satu muka, atau **Salin ke lajur…** untuk satu medan.
3. Isi **Jumlah lajur** (termasuk lajur 1) dan **Jarak antara lajur (pt)**, kemudian **Salin**.
4. Semak dengan **Contoh**. Medan yang sudah ada di lajur itu tidak disalin dua kali.

Jarak ialah ukuran dari lajur 1 ke lajur 2. Sebagai panduan, 1 cm lebih kurang 28.3 pt. Kalau Auto bulatan mengesan beberapa lajur, jaraknya diisi sendiri.

Bilangan unit dalam report tidak terhad kepada lajur pada borang. Contohnya borang 2 lajur dengan 3 unit akan jadi 2 set borang: unit 1 dan 2 pada set pertama, unit 3 pada set kedua.

## 9. Isi report

Buka template dan tekan **Report baru**. Report baru bermula dengan nilai lalai, dan setiap isian disimpan sendiri.

- **Tajuk report** jadi nama fail PDF, jadi guna nama yang jelas seperti lokasi atau asset tag.
- **Tab muka:** borang yang ada beberapa muka mempunyai satu tab setiap muka, dan hanya item muka itu dipaparkan. Nombor pada tab ialah berapa item belum diisi, dan ✓ bermaksud semua sudah diisi. Item yang ada di beberapa muka diisi sekali sahaja, pada muka pertama ia muncul. Butang di bawah pergi ke muka sebelum atau seterusnya.
- **Satu item satu baris:** nama di kiri dan jawapan di kanan. Skrin lebar memaparkan dua item sebelah-menyebelah.
- **Dua pilihan**, macam Yes/No, ialah toggle. Tekan untuk ke pilihan kedua, kemudian kosong, kemudian pilihan pertama semula. Hijau ialah pilihan pertama, merah pilihan kedua dan kelabu **–** ialah kosong.
- **Tiga pilihan ke atas**, macam Low/Med/High, ialah butang. Tekan jawapan, atau **–** untuk kosong.
- **Unit:** tekan **+ Tambah unit** atau **Padam unit** (tekan dua kali).
- **Set pilihan setiap unit** dipaparkan sebagai jadual. Tekan satu petak untuk bertukar ke pilihan seterusnya, hingga kosong, kemudian berulang.
- **⋯** di atas lajur menetapkan **semua item** unit itu. Setiap tekan pergi ke langkah seterusnya:
  1. tekan pertama: semua jadi pilihan pertama, contohnya Normal
  2. tekan kedua: semua dikosongkan
  3. tekan ketiga: semua ikut nilai lalai (dilangkau kalau sama dengan pilihan pertama)

  Ia menimpa pilihan yang sudah dibuat, jadi guna sebelum tukar item satu-satu. Selepas satu item ditukar, tekan seterusnya bermula semula dari langkah 1.
- **Kosong** atau **–** bermaksud tiada tanda. Kalau borang ada pilihan bercetak `-`, pilihan itu berasingan dan akan ditanda.
- **Pratonton** menunjukkan muka yang sedang diisi seperti dalam PDF. PDF sentiasa ada semua muka.
- **Gaya baru** menukar variasi huruf supaya nampak lain. Ia terpakai pada semua report.

| Butang | Fungsi |
|---|---|
| **Tandakan siap** | Tukar status dari Draf ke Siap. Report masih boleh diubah; tekan semula untuk kembali ke Draf. |
| **Muat turun PDF** | Simpan report ini sebagai PDF |
| **Duplikat report** | Salin semua isian ke report baru sebagai Draf. Tandatangan yang dibuat dalam report tidak disalin. |
| **Padam report** | Tekan dua kali. Tidak boleh dikembalikan. |

### Senarai report

- **Cari report…** mencari ikut tajuk. Report terbaru di atas.
- Label **Siap** atau **Draf** menunjukkan status.
- Untuk template yang ada unit, label merah seperti **2 Abnormal** menunjukkan berapa item diisi dengan pilihan kedua.
- **Padam** di bawah memadam **template bersama semua reportnya**. Tekan dua kali, dan tidak boleh dikembalikan.

## 10. Tandatangan

### Tambah medan tandatangan pada borang

Dalam Reka, pilih alat **Tandatangan** dan seret di tempat tandatangan patut diletak. Kemudian tetapkan **Siapa tandatangan**:

- **Isi setiap report**: pilih atau buat tandatangan dalam setiap report. Sesuai untuk kebanyakan borang.
- **Saya (tandatangan tersimpan)**: tandatangan sendiri keluar dalam setiap report secara automatik.

### Simpan tandatangan untuk diguna lagi

1. Di skrin utama, tekan **Tulisan**.
2. Di **Tandatangan tersimpan**, tekan **+ Tambah tandatangan**.
3. Tandatangan dalam kotak, atau tekan **Atau upload gambar tandatangan**. Guna gambar di atas kertas putih; latar kertas dibuang sendiri.
4. Taip **Nama**, kemudian tekan **Sahkan**. **Padam semula** mengosongkan kotak, dan **Batal** untuk keluar.

Boleh simpan seberapa banyak yang perlu. Tukar nama dengan menaip semula. **Tandatangan semula** menggantikan tandatangan, dan **Buang** memadamnya (tekan dua kali). Report yang sudah menggunakannya tetap ada salinannya.

**Tandatangan saya**, di skrin yang sama, ialah tandatangan sendiri. Ia dipakai untuk medan yang ditetapkan kepada **Saya**, dan boleh juga dipilih dalam mana-mana report. Kalau ia ditukar, report lama yang ada medan **Saya** pun ikut berubah apabila PDF dimuat turun semula.

### Tandatangan dalam report

1. Buka report dan tekan **Tandatangan di sini**.
2. Semak **Tarikh tandatangan**. Ia bermula dengan tarikh hari ini.
3. Tekan satu tandatangan di **Guna tandatangan tersimpan**, atau tandatangan dalam kotak dan tekan **Sahkan**.

Untuk simpan tandatangan baru, tandakan **Simpan untuk diguna lagi** dan taip nama sebelum sahkan. Untuk yang sudah ada dalam report, tekan butang **Simpan untuk diguna lagi** di sebelahnya. **Tandatangan semula** menggantikan tandatangan dalam report ini, dan **Buang** memadamnya.

### Tukar tarikh

Di bawah setiap tandatangan dalam report ada **Tarikh tandatangan**. Pilih tarikh lain pada bila-bila masa, atau kosongkan supaya tiada tarikh dicetak. Untuk medan **Saya**, ia bermula dengan tarikh report dibuat.

Untuk cetak tarikh pada borang, tetapkan salah satu dalam Reka:

- **Borang ada ruang Date sendiri:** pilih medan Tarikh itu dan tetapkan **Tarikh diambil dari** kepada tandatangan tersebut. Ia akan ikut tarikh tandatangan dan tiada lagi kotak sendiri dalam report.
- **Borang tiada ruang Date:** pilih medan Tandatangan dan tetapkan **Cetak tarikh tandatangan** kepada **Di bawah tandatangan** atau **Di kanan tandatangan**.

Simpan dan guna tandatangan orang lain hanya dengan izin mereka.

## 11. Export PDF

**Satu report:** buka report dan tekan **Muat turun PDF**.

**Banyak report:**

1. Dalam senarai report, tekan **Export PDF…**
2. Tandakan report. Report berstatus Siap sudah ditanda. Butang **Siap**, **Semua** dan **Kosongkan** untuk pilih cepat.
3. Pilih **Satu PDF gabungan** atau **ZIP · satu PDF setiap report**.
4. Tekan **Export**. Fail masuk ke folder Downloads.

Untuk template PDF, borang asal kekal tajam kerana tulisan ditambah di atasnya.

## 12. Tulisan dan bahasa

Tekan **Tulisan** di skrin utama. Tetapan di sini terpakai pada semua template dan report, termasuk yang lama.

| Tetapan | Fungsi |
|---|---|
| **Bahasa** | EN atau BM |
| **Tandatangan saya** dan **Tandatangan tersimpan** | Lihat [bahagian 10](#10-tandatangan) |
| **Uji tulisan** | Taip apa-apa untuk tengok hasilnya |
| **Saiz tulisan** | 70% hingga 140% |
| **Kesan tulisan tangan** | 0 untuk kemas, 2 untuk paling tidak sekata |
| **Ketebalan pen** | 0 hingga 4 |
| **Huruf dari helaian kau** | Tekan huruf yang tidak cantik hingga merah supaya app guna versi lain huruf itu. Kalau semua versinya merah, huruf itu tetap diguna. |

Aksara yang tiada dalam set huruf, seperti `<`, `>` dan `µ`, ditinggalkan kosong.

## 13. Sandaran dan tukar peranti

Semua data disimpan **dalam peranti dan browser itu sahaja**. Data di telefon tidak muncul di laptop dengan sendirinya, dan tiada salinan di internet.

| Fail | Kandungan |
|---|---|
| **Sandaran semua data** | Semua template dan report, **Tandatangan saya**, **Tandatangan tersimpan** dan tetapan tulisan |
| **Export template** | Satu template tanpa report. Sesuai untuk dikongsi. Nilai medan "Kongsi dengan semua report" ikut sekali. |

### Pindah ke peranti lain

1. Peranti lama: tekan **Sandaran semua data** dan simpan fail `.json`.
2. Hantar fail itu ke peranti baru.
3. Peranti baru: tekan **Buka sandaran** dan pilih fail tersebut.

Kalau peranti baru sudah ada **Tandatangan saya**, tandatangan itu kekal dan yang dalam sandaran tidak dipakai. Begitu juga tetapan tulisan yang sudah diubah di situ. Tandatangan tersimpan dalam sandaran ditambah kepada yang sedia ada. Sandaran dari v2 masih boleh dibuka, tetapi tiada tandatangan tersimpan di dalamnya.

> Buka sandaran pada peranti yang masih ada data akan menghasilkan **template berganda**. Report sedia ada tidak ditimpa. Ia bukan cara untuk segerakkan dua peranti.

Fail sandaran mengandungi semua tandatangan tersimpan. Simpan secara peribadi, dan jangan letak dalam repository GitHub yang public.

## 14. Masalah biasa

| Masalah | Penyelesaian |
|---|---|
| `Failed to fetch dynamically imported module … lib/pdf.min.mjs` | Folder `lib` tiada dalam repository. Seret folder `lib` itu sendiri ke halaman upload GitHub, supaya nama fail bermula dengan `lib/`. |
| Auto bulatan tidak jumpa apa-apa | Borang itu mungkin scan, atau ejaan tidak sama dengan yang bercetak. Guna alat **Bulatan**. |
| Alat Perkataan kata "tiada perkataan dijumpai" | Tekan tepat atas perkataan yang berwarna. Kalau tiada warna langsung, muka itu tiada teks; guna **Bulatan**. |
| "Seret dahulu untuk set pertama" | Seret satu set dahulu. Tekan sekali hanya untuk baris seterusnya. |
| Isian lama hilang selepas ubah Reka | Nama medan atau pilihan sudah ditukar. Kembalikan nama asal. |
| Tulisan terlalu kecil | Petak terlalu kecil untuk teks itu. Lebarkan atau tinggikan petak, atau pendekkan teks. |
| Remarks terpotong | Tinggikan petak, atau kecilkan **Saiz tulisan** atau **Jarak baris**. |
| Tarikh tandatangan tidak keluar pada borang | Dalam Reka, tetapkan **Cetak tarikh tandatangan** atau **Tarikh diambil dari**. Lihat [bahagian 10](#10-tandatangan). |
| Tandatangan saya tidak keluar | Simpan dahulu dalam **Tulisan**, dan pastikan medan ditetapkan kepada **Saya**. |
| "Fail ini bukan sandaran Isi Report." | Fail yang dipilih salah. Buka fail template dengan **Import template**, dan sandaran dengan **Buka sandaran**. |
| ✓ terletak di tempat yang salah | Kotak ☐ pada borang tidak dapat dibaca. Dalam Reka, pilih set itu dan seret setiap ✓, kemudian semak dengan **Contoh**. |
| App masih versi lama | Buka dengan internet, tutup, kemudian buka semula. Pastikan nombor versi dalam `sw.js` sudah dinaikkan. |

## 15. Fail dalam repository

| Fail | Fungsi |
|---|---|
| `index.html` | Seluruh app |
| `sw.js` | Membolehkan app berfungsi tanpa internet; nombor versi ada di sini |
| `manifest.json` | Maklumat untuk install |
| `icon-192.png`, `icon-512.png` | Ikon app |
| `lib/` | pdf.js (Apache-2.0) untuk baca PDF dan pdf-lib (MIT) untuk hasilkan PDF. Susunan folder mesti kekal. |

Letak app ini dalam folder atau repository sendiri, berasingan dari app lain.
