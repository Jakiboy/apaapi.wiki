# Apaapi Rating Documentation

This document guide you on how to utilize the Apaapi rating (Scraper).

### ⚡ Initialization:

To use the Apaapi product, it needs to be imported into your project and initialized (No credentials required).

```php

use Apaapi\includes\Rating;

$rating = new Rating(keyword: '_KEYWORD_', local: '_LOCALE_', tag: '_TAG_');

```

---

### ⚡ Get:

The `get()` method is designed to retrieve only a single product rating.

* Accept: `String` ASIN, ISBN

```php

$rating = new Rating(keyword: 'B09G8XNW16');
$data = $rating->get();

```

---

### ⚡ Scraper:

This class inherits from the Apaapi scraper and uses the **HTML DOM** with specific **selectors** to get data.

#### Override base URL

Use `setBaseUrl()` method to override the base URL.

```php

$rating->setBaseUrl();

```

#### Override selectors

Use `setSelectors()` method to override the selectors array.

```php

$rating->setSelectors();

```
