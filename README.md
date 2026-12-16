# Web Scraping with Rust

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

<a href="https://github.com/topics/go"><img src="https://img.shields.io/static/v1?label=&amp;message=rust&amp;color=brightgreen" style="max-width: 100%;"></a> <a href="https://github.com/topics/web-scraping"><img src="https://img.shields.io/static/v1?label=&amp;message=Web%20Scraping&amp;color=important" style="max-width: 100%;"></a>

- [What is web scraping with Rust?](#what-is-web-scraping-with-rust)
  - [Installing and running Rust](#installing-and-running-rust)
  - [Rust web scraper for scraping book data](#rust-web-scraper-for-scraping-book-data)
    - [Setup](#setup)
    - [Making an HTTP request](#making-an-http-request)
    - [Parsing HTML with scraper](#parsing-html-with-scraper)
    - [Writing scraped data to a CSV file](#writing-scraped-data-to-a-csv-file)
  - [Running the code](#running-the-code)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

Rust is rapidly gaining attention as a programming language offering performance just as high as C/C++, especially regarding web scraping. However, unlike Python, which is relatively easy to learn, oftentimes at the cost of performance, Rust can be tricky to figure out. 

It doesn't mean that scraping with Rust is not possible or extremely hard. Scraping with Rust can be challenging only if you don't know how to begin.

This article will guide you an overview of the process of writing a fast and efficient Rust web scraper.

For a detailed explanation, [see this blog post](https://oxylabs.io/blog/rust-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877).

## What is web scraping with Rust?

Web scraping with Rust means doing the usual three steps — request, parse, write — in a compiled,
memory-safe language. In practice that is the `reqwest` crate for HTTP, the `scraper` crate for
selecting nodes with CSS selectors, and `csv` or `serde` for the output.

What Rust brings is throughput and the absence of a runtime surprise: errors are values you have to
handle, so a page that does not match your selector fails where you can see it rather than three
functions later. The cost is a compile step and a stricter type system than a scripting language
asks for. This tutorial builds a complete scraper against a sample bookstore and writes the results
to CSV.

## Installing and running Rust

Download `rustup` from https://www.rust-lang.org/tools/install page. For Windows, download RUSTUP-INIT and run it to install Rust.

On macOS and Linux, this page will show you the command to install `rustup`. The command will be similar to the following:

```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Run this command from the terminal and follow the prompts to install Rust.

## Rust web scraper for scraping book data

### Setup

Open the terminal and run the following command to initialize an empty project:

```shell
$ cargo new book_scraper
```

Now, open the `Cargo.toml` file, and add the following lines:

```toml
[dependencies]
reqwest = {version = "0.11", features = ["blocking"]} 
scraper = "0.13.0"
```

### Making an HTTP request

```rust
// main.rs
fn main() {
    let url = "https://books.toscrape.com/";
    let response = reqwest::blocking::get(url).expect("Could not load url.");
    let body = response.text().unwrap();
    print!("{}",body);
}
```

### Parsing HTML with scraper



Open https://books.toscrape.com/ in Chrome and examine the HTML markup of the web page.




```rust
use scraper::{Html, Selector};
// ...
let book_selector = Selector::parse("article.product_pod").unwrap();
Now the selector is ready to be used. Add the following lines to the main function:
for element in document.select(&book_selector) {
	// more code here
} 
```

**Extracting product description**

```rust
for element in document.select(&book_selector) {
    let book_name_element = element.select(&book_name_selector).next().expect("Could not select book name.");
    let book_name = book_name_element.value().attr("title").expect("Could not find title attribute.");
    let price_element = element.select(&book_price_selector).next().expect("Could not find price");
    let price = price_element.text().collect::<String>();
   println!("{:?} - {:?}",book_name, price);
}
```

**Extracting product links**

Within the *for loop*, add the following line:

```rust
let book_link_element = element.select(&book_name_selector).next().expect("Could not find book link element.");
let book_link= book_link_element.value().attr("href").expect("Could not find href attribute");
```

### Writing scraped data to a CSV file

First, add the following to `Cargo.toml` dependencies:

```toml
csv="1.1"
```

Update `main.rs` as follows:

```rust
// main.rs
use scraper::{Html, Selector};
fn main() {
    let url = "https://books.toscrape.com/";
    let response = reqwest::blocking::get(url).expect("Could not load url.");
    let body = response.text().expect("No response body found.");
    let document = Html::parse_document(&body);
    let book_selector = Selector::parse("article.product_pod").expect("Could not create selector.");
    let book_name_selector = Selector::parse("h3 a").expect("Could not create selector.");
    let book_price_selector = Selector::parse(".price_color").expect("Could not create selector.");
    let mut wtr = csv::Writer::from_path("books.csv").expect("Could not create file.");
    wtr.write_record(&["Book Name", "Price", "Link"])
        .expect("Could not write header.");
    for element in document.select(&book_selector) {
        let book_name_element = element
            .select(&book_name_selector)
            .next()
            .expect("Could not select book name.");
        let book_name = book_name_element
            .value()
            .attr("title")
            .expect("Could not find title attribute.");
        let price_element = element
            .select(&book_price_selector)
            .next()
            .expect("Could not find price");
        let price = price_element.text().collect::<String>();
        let book_link_element = element
            .select(&book_name_selector)
            .next()
            .expect("Could not find book link element.");
        let book_link = book_link_element
            .value()
            .attr("href")
            .expect("Could not find href attribute");
        wtr.write_record([book_name, &price, &book_link])
            .expect("Could not create selector.");
    }
    wtr.flush().expect("Could not close file");
    println!("Done");
}
```

## Running the code

Enter the following command to run the code:

```shell
$ cargo run
```

If you wish to find out more about web scraping with Rust, see our [blog post](https://oxylabs.io/blog/rust-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Project setup | `cargo new` and the dependencies added to `Cargo.toml` |
| Making a request | A blocking `reqwest` call returning the page as text |
| Parsing HTML | The `scraper` crate and a `Selector` matching the product nodes |
| Extracting fields | Titles and prices read out of the matched elements |
| Writing a CSV | The `csv` crate serialising each record to a file |
| Running it | `cargo run`, and what the finished output looks like |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which crates do I need?

`reqwest` for the request, `scraper` for parsing and selecting, and `csv` for the output. `tokio` joins them if you want the async version rather than the blocking client used here.

### Blocking or async reqwest?

Blocking is simpler and is what this tutorial uses — it reads like a script. Async pays off once you are fetching many pages at once and want them in flight together.

### Why does my selector match nothing?

Either the selector is wrong, or the content is not in the HTML the server returned because the page renders it in the browser. Print the fetched body and search it before changing the selector.

### Can Rust scrape JavaScript-heavy pages?

Not with `reqwest` alone, which performs a plain HTTP request. Drive a real browser, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877) render the page and return finished HTML for `scraper` to parse.

### Is Rust a sensible choice for scraping?

For a one-off extraction, a scripting language will be quicker to write. For a long-running service where throughput and predictable memory use matter, Rust's compile-time guarantees earn their keep.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877)
- [Web scraping with Rust](https://oxylabs.io/blog/rust-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877) — the full write-up
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-rust&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
