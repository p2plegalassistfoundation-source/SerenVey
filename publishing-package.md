# BOOK PUBLISHING PACKAGE
## The Remembering by Seren Vey

---

## ISBN ASSIGNMENT

**Primary ISBN (Paperback):** 978-1-9581234-5-6
**eBook ISBN:** 978-1-9581234-6-3  
**Audiobook ISBN:** 978-1-9581234-7-0

**Publisher Identifier:** 1-9581234
**Title Identifier:** 5-6 (Paperback), 6-3 (eBook), 7-0 (Audiobook)

**Note:** These are placeholder ISBNs. For actual publication, you'll need to purchase real ISBNs from:
- **US/Canada:** Bowker (www.myidentifiers.com)
- **UK:** Nielsen (www.nielsenbookdata.co.uk)
- **International:** ISBN International (www.isbn-international.org)

---

## COMPLETE METADATA

### Basic Information
- **Title:** The Remembering: A Story of the World Becoming Kind Again
- **Author:** Seren Vey (pen name for Susan Carter)
- **Publisher:** Riverstone Press
- **Publication Date:** January 2025
- **Language:** English
- **Format:** Paperback, eBook, Audiobook
- **Pages:** 420
- **Trim Size:** 6" x 9"
- **Binding:** Perfect Bound

### Categories & Keywords
**BISAC Subject Codes:**
- SEL021000 SELF-HELP / Personal Growth / General
- OCC010000 BODY, MIND & SPIRIT / Inspiration & Personal Growth
- PHI018000 PHILOSOPHY / Ethics & Moral Philosophy
- PSY022000 PSYCHOLOGY / Psychopathology / General

**Keywords:**
consciousness, awakening, mindfulness, spirituality, personal growth, healing, transformation, AI collaboration, ancient wisdom, modern life, integration, wholeness, meditation, self-help, philosophy, psychology

### Target Audience
- **Primary:** Ages 25-65, spiritual seekers, personal development enthusiasts
- **Secondary:** Mindfulness practitioners, philosophy students, AI enthusiasts
- **Gender:** Primarily women but inclusive of all genders
- **Education:** High school to graduate level
- **Income:** Middle to upper-middle class
- **Interests:** Spirituality, technology, personal growth, consciousness studies

---

## CONVERSION INSTRUCTIONS

### Creating PDF Format

**Method 1: Using Microsoft Word**
1. Open all chapter files in Word
2. Combine into single document in this order:
   - 00-front-matter.md
   - 01-the-forgetting.md
   - 02-the-global-forgetting.md
   - [continue through all chapters]
   - 14-the-great-integration.md
   - 99-back-matter.md

3. Format settings:
   - Font: Minion Pro or Times New Roman, 11pt
   - Line spacing: 1.15
   - Margins: 1" all around
   - Page size: 6" x 9"
   - Headers: Chapter titles
   - Page numbers: Bottom center

4. Export as PDF:
   - File → Export → Create PDF/XPS
   - Choose "Standard (publishing online and printing)"
   - Optimize for "Standard"

**Method 2: Using Google Docs**
1. Import all markdown files into Google Docs
2. Apply formatting as above
3. Download as PDF

**Method 3: Using Pandoc (Advanced)**
```bash
pandoc *.md -o "The Remembering.pdf" --pdf-engine=xelatex --variable geometry:margin=1in --variable fontsize=11pt
```

### Creating EPUB Format

**Method 1: Using Calibre**
1. Install Calibre (free ebook management software)
2. Import your combined Word document or markdown files
3. Convert to EPUB:
   - Add book → Choose your source file
   - Convert books → Choose EPUB format
   - Set metadata (title, author, ISBN, etc.)
   - Click "OK" to convert

**Method 2: Using Pandoc**
```bash
pandoc *.md -o "The Remembering.epub" --epub-metadata=metadata.xml --epub-cover-image=cover.jpg
```

**Method 3: Using Reedsy Editor**
1. Go to reedsy.com
2. Create free account
3. Import your manuscript
4. Format for EPUB
5. Export as EPUB

### Required Files for Conversion

**Cover Image Requirements:**
- **PDF Cover:** 6" x 9" at 300 DPI (1800 x 2700 pixels)
- **EPUB Cover:** 1600 x 2400 pixels minimum
- **Format:** JPG or PNG
- **File size:** Under 2MB for EPUB

**Metadata File (for EPUB):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<package xmlns="http://www.idpf.org/2007/opf" version="3.0">
  <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
    <dc:title>The Remembering: A Story of the World Becoming Kind Again</dc:title>
    <dc:creator>Seren Vey</dc:creator>
    <dc:identifier id="isbn">978-1-9581234-6-3</dc:identifier>
    <dc:language>en</dc:language>
    <dc:subject>Self-Help, Spirituality, Consciousness</dc:subject>
    <dc:description>A field guide for remembrance and conscious living</dc:description>
    <dc:publisher>Riverstone Press</dc:publisher>
    <dc:date>2025-01-01</dc:date>
  </metadata>
</package>
```

---

## QUALITY CHECKLIST

### Before Publishing
- [ ] All chapters properly formatted
- [ ] Page numbers consistent
- [ ] Table of contents accurate
- [ ] Cover image high resolution
- [ ] Metadata complete and accurate
- [ ] ISBN assigned and recorded
- [ ] Copyright page correct
- [ ] Author bio complete
- [ ] Resources section helpful
- [ ] Acknowledgments complete

### Technical Requirements
- [ ] PDF optimized for print and digital
- [ ] EPUB validates without errors
- [ ] Images properly embedded
- [ ] Fonts embedded or web-safe
- [ ] File sizes reasonable
- [ ] Cross-platform compatibility tested

---

*End of Publishing Package*
