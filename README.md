# Piotr Krosniak
### Data platforms, cloud engineering and applied AI

I build systems that turn operational data into decisions. My work with UNICEF has included integrating vaccine stock reports, migrating a global health platform to Azure and building an AI assistant that handles more than 5,000 interactions a month.

I work across Python, PostgreSQL, Azure and AWS, from database design and API integration to deployment pipelines. My background in spatial planning and social research shapes how I approach problems in public health and logistics.

## Start with the code

| Project | What to look at |
| :--- | :--- |
| [Inventory data quality with Amazon Bedrock](https://github.com/PiotrKrosniak/bedrock-data-quality) | A runnable demo with Python checks, a tested Terraform IAM policy and an AWS CodeBuild pipeline definition. Only aggregate counts go to the model. |
| [Vaccine demand forecasting](https://github.com/PiotrKrosniak/ai4Vaccinations) | A BCG forecasting notebook and the data preparation behind it. |
| [Government expenditure classification](https://github.com/PiotrKrosniak/cofog_classifier-) | Training a two-level model to classify budget lines by function of government. |
| [Parcel and terrain viewer](https://github.com/PiotrKrosniak/tous-map) | A web GIS prototype for exploring land in Tous, Spain. |

## Infrastructure and delivery

- **Terraform** · [Policy module](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/infra/main.tf) and [tests](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/infra/policy.tftest.hcl) for single-model access.
- **CI/CD** · [GitHub Actions deployment to AWS Lightsail](https://github.com/PiotrKrosniak/eapro-mdp-tool/blob/HEAD/.github/workflows/main.yml) and [test-gated release packaging](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/Makefile).
- **Amazon Bedrock** · [Converse integration](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/quality.py) with [offline tests](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/test_quality.py) for the data sent to the model.

[Technical articles on Medium](https://medium.com/@piotrkrosniak) · Valencia, Spain
