<a className="gh-badge" href="https://datahub.io/core/uk-sic-2007-condensed"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

A British company can register as a camel farmer, code 01440, or a space transport firm, code 51220. Real estate gets just six of the 731 codes; manufacturing gets 259. These are the condensed UK Standard Industrial Classification (SIC 2007) codes that companies use to describe their business when filing with Companies House, each with its industry section.

## Data

List of the Office for National Statistics (ONS) codes for the economic activity of businesses, in the condensed version that Companies House accepts. Only codes in the condensed list can be used in filings to Companies House. SIC 2007 was adopted from 1 January 2008, and this was still the list Companies House gave in December 2026.

Codes have five digits, and the first is 0 for farming, fishing and mining, so read `sic_code` as text. Two codes are for companies that don't trade: 74990 (non-trading) and 99999 (dormant).

## Preparation

Codes and descriptions are those of the [condensed SIC list in CSV format](https://assets.publishing.service.gov.uk/media/5a7f8639e5274a2e87db65e1/SIC07_CH_condensed_list_en.csv) on the [Companies House page](https://www.gov.uk/government/publications/standard-industrial-classification-of-economic-activities-sic). The section letter and name were added from the structure of SIC 2007.

Before December 2026 this file dropped the first 0 from 56 codes, had stray words at the end of a few descriptions and cut five section names short.

## License

Adapted from [data](https://www.gov.uk/government/publications/standard-industrial-classification-of-economic-activities-sic) from the Office for National Statistics licensed under the Open Government Licence v.3.0.