# Tyomarkkinatori.fi Scraper

![banner](https://i.ibb.co/F2PT0Wp/tyomarkkinatori-cover.png)

Automate job data extraction from Tyomarkkinatori.fi, Finland's comprehensive job marketplace. This powerful scraper collects job listings including positions, descriptions, locations, publication dates, and application deadlines across all Finnish regions and industries. Perfect for recruiters monitoring the Finnish job market, HR professionals analyzing hiring trends, and researchers studying Finland's employment landscape. Get structured data in JSON format with detailed information about job opportunities.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-kJ2nGVfeabe7tAhKe-1SLyJMIDga-401774720_10160973366828584_5781415773300692411_n.jpg" alt="Tyomarkkinatori.fi Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/tyomarkkinatori-fi-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


👋 Welcome to the Tyomarkkinatori.fi Scraper, an actor designed to help you gather job listings from tyomarkkinatori.fi! With this actor, you can easily search for jobs across different industries and locations in Finland.

## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.1.1` |
| **Last Update** | Dec 1, 2025 |

---



The Tyomarkkinatori.fi Scraper is a web scraping tool designed to extract job listings from tyomarkkinatori.fi. It was created to make it easier for job seekers, recruiters, and researchers to find and analyze available job opportunities in Finland's dynamic job market.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `tyomarkkinatori-fi-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

Here are some typical scenarios in which the Tyomarkkinatori.fi Scraper can be useful:

- **Job Seekers** can use the scraper to find positions matching their skills and interests
- **Recruiters** can use the scraper to monitor Finnish market trends and competitor job postings
- **HR Professionals** can use the scraper to analyze hiring trends across different Finnish regions
- **Market Researchers** can use the scraper to study employment patterns in Finland
- **Job Aggregators** can use the scraper to populate their databases with Finnish job listings

## Input 📥

To use this actor, you need to provide the following input:

- Field: **startUrls**
  - Type: array
  - Required: Yes
  - Description: One or more search URLs from tyomarkkinatori.fi to start scraping from
  - Example: `https://tyomarkkinatori.fi/henkiloasiakkaat/avoimet-tyopaikat/?ae=NOW&f=NOW&p=0&ps=30&q=software`

- Field: **maxItems**
  - Type: integer
  - Required: Yes
  - Description: Maximum number of job listings to scrape
  - Default: 100
  - Minimum: 1

## Input Schema Example

```json
{
  "startUrls": [
    {
      "url": "https://tyomarkkinatori.fi/henkiloasiakkaat/avoimet-tyopaikat/?ae=NOW&f=NOW&p=0&ps=30&q=software"
    }
  ],
  "maxItems": 100
}
```

## How many listings can the Tyomarkkinatori.fi Scraper extract?

The Tyomarkkinatori.fi Scraper uses pagination to extract job listings from tyomarkkinatori.fi. You can control the number of listings to scrape by setting the `maxItems` input parameter. The scraper will automatically handle pagination and stop once it reaches the specified limit.

## Why use the Tyomarkkinatori.fi Scraper?

- ⚡️ **Fast** - The scraper efficiently handles pagination and complex search parameters.

- 🤙 **Easy to use** - Simply input your search URL and maxItems to get started.

- 🇫🇮 **Finland-focused** - Specifically designed for the Finnish job market.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring reliable performance.

- 📊 **Structured Data** - Get clean, structured JSON data ready for analysis or integration.

## How to Use

1. Go to [tyomarkkinatori.fi](https://tyomarkkinatori.fi/)
2. Search for jobs using the website's search functionality
3. Copy the search results URL
4. Paste it into the `startUrls` field in the actor input
5. Set your desired `maxItems` limit
6. Run the actor and collect your data!

## FAQ 💬

- **What is Tyomarkkinatori.fi?**

  Tyomarkkinatori.fi is a Finnish job marketplace that connects employers with job seekers across Finland. It features a wide range of job opportunities across various industries and sectors.

- **How can I find specific jobs on Tyomarkkinatori.fi?**

  You can find jobs by visiting tyomarkkinatori.fi and using their search function with keywords, locations, and filters. The Tyomarkkinatori.fi scraper automates this process by extracting listings based on your search URL.

- **Can I use the Tyomarkkinatori.fi scraper to apply for jobs?**

  No, the Tyomarkkinatori.fi scraper is for data extraction and analysis only. It should not be used to submit applications or interact with the website beyond scraping publicly available job listings.

- **What types of jobs can the Tyomarkkinatori.fi scraper find?**

  The scraper can find any type of job listed on tyomarkkinatori.fi, including:

  - Permanent positions
  - Temporary contracts
  - Part-time jobs
  - Full-time positions
  - Internships
  - Various industries and sectors

- **What if the website changes?**

  Website changes may affect the scraper's functionality. In such cases, our team will update the scraper to maintain compatibility. We regularly monitor and maintain our scrapers to ensure reliable operation.

- **Is there a limit to how many jobs I can scrape?**

  You can set any `maxItems` value you want. However, keep in mind that the actual number of results may be limited by what's available on the website for your specific search.

## Need to scrape other job platforms?

Here are some other job platform scrapers you might find useful:

- Sweden 🇸🇪

  - [Arbetsformedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper)

- Germany 🇩🇪

  - [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper)

- Netherlands 🇳🇱

  - [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)

- United Kingdom 🇬🇧

  - [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper)
  - [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)

- France 🇫🇷

  - [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)

- Switzerland 🇨🇭

  - [Jobs.ch Scraper](https://apify.com/lexis-solutions/jobs-ch-scraper)

- Czech Republic 🇨🇿

  - [Jobs.cz Scraper](https://apify.com/lexis-solutions/jobs-cz-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://tyomarkkinatori.fi

