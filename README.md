[Leads Finder](https://apify.com/microworlds/leads-finder?fpr=data)

# 🚀 Leads Finder

> Scrape high quality leads for your marketing and sales needs. Scraper pulls up to 10k leads per run. Similar to Apollo

## Granular Filters

![Search Filters](https://images.apifyusercontent.com/XDQIu7tgS6BGQaXyBGZSJRcbGpMo81HsS_i2zTJbQn4/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMudXMtZWFzdC0xLmFtYXpvbmF3cy5jb20vemZ0bzJoRW1uWFB5SDhLSnktaXNzdWUtaFBEQmVhRHpBaUExYldPZ2ItdzBUbm50UkN0RS1sZWFkcy1nZW5lcmF0b3ItZmlsdGVycy5wbmc.webp)

## ✨ Features

- 🔎 Granular Search Filters: Apply filters to get leads that match your needs
- 📊 **Rich Lead Data**: Get comprehensive information including:

- Professional details (name, title, LinkedIn profile)
- Contact information (work email, work phone number)
- Company information
- Social media profiles
- 🔒 **Data Privacy**: Secure handling of sensitive information

## 🎯 Use Cases

- **Sales Prospecting**: Find qualified leads with verified contact information
- **Market Research**: Gather insights about companies and their employees
- **Lead Generation**: Build targeted contact lists for your business
- **Competitor Analysis**: Monitor industry professionals and their movements

## 📊 Output Format

The actor returns detailed lead information in JSON, Excel, CSV or HTML table formats, including:

- Personal information (name, title, location)
- Contact details (email, phone)
- Professional profiles (LinkedIn, Twitter, GitHub)
- Company information
- Department and function details

### Sample Output

```
{
  "first_name": "Satya",
  "last_name": "Nadella",
  "email": "<redacted>",
  "linkedin_url": "http://www.linkedin.com/in/satyanadella",
  "headline": "Chairman and CEO at Microsoft",
  "title": "Chairman and CEO",
  "image": "https://media.licdn.com/dms/image/v2/C5603AQHHUuOSlRVA1w/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1579726625398?e=2147483647&v=beta&t=Rr7WT9uBM0byOij0oT_KirejIMVE4HK4r8NGIp0zjdI",
  "street_address": "",
  "city": "Redmond",
  "state": "Washington",
  "country": "United States",
  "postal_code": null,
  "sanitized_address": "Redmond, WA, USA",
  "time_zone": "America/Los_Angeles",
  "seniority": "c_suite",
  "domain_is_catchall": false,
  "departments": ["c_suite"],
  "organization_name": "Microsoft",
  "organization_primary_domain": "microsoft.com",
  "organization_website_url": "http://www.microsoft.com",
  "organization_linkedin_url": "http://www.linkedin.com/company/microsoft",
  "organization_twitter_url": "https://twitter.com/microsoft",
  "organization_facebook_url": "https://facebook.com/Microsoft",
  "organization_crunchbase_url": null,
  "organization_primary_phone": "+1 800-642-7676",
  "organization_formatted_phone": "+18006427676",
  "organization_founded_year": 1975
}
```

## 🚀 Getting Started

1. **Run the Actor**: Execute the scraper with your configuration
2. **Download Results**: Get your leads in JSON, Excel, CSV or HTML table formats
3. **Integrate**: Use the data in your CRM or sales automation tools

## 🔒 Privacy & Compliance

- Data is processed securely and confidentially

## 📈 Performance

- **Reliability**: Built-in error handling and retry mechanisms
- **Scalability**: Handle large datasets efficiently. Pull upto 50,000 leads per run.

## 🕒 Timeout

- It can take up to 20 minutes to pull 1000 leads. Please configure your run limit accordingly.

## 💰 Pricing

Pricing is tiered based on your current Apify plan.

- **Free plan**: $7/1000 leads
- **Starter**: $2.5/1000 leads
- **Scale**: $2.2/1000 leads
- **Business**: $2/1000 leads

### 💡 Notes

- Minimum `100` leads per run. If you get less than 100 leads, you'll still be charged for at least 100 leads. Please ensure your search URL yields at least 100 leads.
- Free users have a daily run limit of `2` and are limited by `100` leads per run, charged at `$7/1,000` results.

## ⚠️ Disclaimer

The actor pulls emails at 'best-efforts'. Not all leads may include emails. Currently, it can pull upto ~80% of emails (can be more).

## 🤝 Support

Need help? Open an issue on the "Issues" tab.

---

*Built with ❤️ for sales and marketing professionals*