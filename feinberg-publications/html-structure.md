# Feinberg Publications - HTML Structure Documentation

## Overview

Documentation of the HTML structure for Northwestern University Feinberg School of Medicine recent publications page.

**URL**: https://www.feinberg.northwestern.edu/research/publications/recent-publications.html

## Page Structure

### Main Container
```html
<main>
  <div class="content">
    <ol>
      <li>Publication 1</li>
      <li>Publication 2</li>
      ...
    </ol>
  </div>
</main>
```

### Publication Item Structure
```html
<li>
  <b>Faculty Name 1</b>, <b>Faculty Name 2</b>, Author 3, Author 4.
  <a href="publication-url">Publication Title</a>.
  <i>Journal Name</i>
  Publication Date; Volume(Issue):Pages. DOI
</li>
```

## HTML Elements

### Faculty Names
- **Tag**: `<b>` or `<strong>`
- **Pattern**: Bold text at beginning of list item
- **Format**: "Last Name Initials" (e.g., "Ostrominski JW")
- **Multiple**: Comma-separated
- **Northwestern Faculty**: Typically first 1-3 authors

### Publication Title
- **Tag**: `<a>`
- **Pattern**: Link element within list item
- **Attributes**: `href` contains DOI or PubMed link
- **Format**: Sentence case or title case
- **Length**: 50-200 characters typical

### Journal Name
- **Tag**: `<i>` or `<em>`
- **Pattern**: Italicized text after title
- **Format**: Full journal name or abbreviation
- **Examples**: "Diabetes Care", "Circulation", "J Cell Biol"

### Publication Date
- **Pattern**: Text after journal name
- **Formats**:
  - "YYYY Mon" (e.g., "2026 Dec")
  - "YYYY Mon DD" (e.g., "2026 Dec 08")
  - "Mon YYYY" (e.g., "Dec 2026")
- **Parsing**: Flexible date extraction required

### Volume/Issue/Pages
- **Pattern**: After date, format "Volume(Issue):Pages"
- **Examples**: "15(1):2601370", "225(3)"
- **Optional**: May be missing for ahead-of-print articles

### DOI/Identifiers
- **Pattern**: End of list item
- **Formats**:
  - "doi:10.xxxx/xxxxx"
  - "pii:xxxxx"
  - "PMID:xxxxx"
- **Optional**: Not always present

## CSS Selectors

### Main Content
```css
main
div.content
body
```

### Publication Lists
```css
ol
ol li
```

### Faculty Names
```css
li b
li strong
```

### Titles
```css
li a
```

### Journals
```css
li i
li em
```

## XPath Selectors

### All Publications
```xpath
//main//ol/li
//div[@class='content']//ol/li
//body//ol/li
```

### Faculty Names
```xpath
//li/b
//li/strong
```

### Titles
```xpath
//li/a
```

## BeautifulSoup Patterns

### Find Main Content
```python
main_content = soup.find('main') or soup.find('div', class_='content') or soup.body
```

### Find Publication Lists
```python
ol_elements = main_content.find_all('ol')
```

### Find List Items
```python
items = ol.find_all('li')
```

### Extract Faculty Names
```python
bold_elements = item.find_all(['b', 'strong'])
faculty_names = [bold.get_text(strip=True) for bold in bold_elements]
```

### Extract Title
```python
link = item.find('a')
title = link.get_text(strip=True) if link else ""
```

### Extract Full Text
```python
text = item.get_text(strip=True)
```

## Edge Cases

### Missing Elements
- Some publications may lack faculty names in bold
- Titles may not be linked
- Journal names may not be italicized
- Dates may be in various formats

### Multiple Formats
- Ahead-of-print articles have different structure
- Review articles may have different formatting
- Conference abstracts may be included

### Special Characters
- Unicode characters in author names (é, ñ, ü, etc.)
- Special symbols in titles (Greek letters, mathematical symbols)
- HTML entities (&amp;, &nbsp;, etc.)

## Validation Rules

### Minimum Publication Data
- **Required**: Title (min 20 characters)
- **Required**: At least one author/faculty name
- **Optional**: Journal name
- **Optional**: Publication date
- **Optional**: DOI/identifiers

### Quality Checks
- Title length: 20-200 characters
- Faculty names: 1-10 per publication
- Date format: Parseable to YYYY-MM-DD
- Text length: Min 50 characters total

## Update History

- **Last Verified**: January 16, 2026
- **Page Structure**: Stable since 2024
- **Changes**: None recent
- **Next Review**: April 2026

## Notes

- Page structure may change without notice
- Always implement fallback parsing strategies
- Test scraper after any Feinberg website updates
- Monitor for HTTP errors and timeouts
