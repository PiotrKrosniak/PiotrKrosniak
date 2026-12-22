# Piotr Krosniak
### Data platforms, cloud engineering and applied AI

I build systems that turn operational data into decisions. My work with UNICEF has included integrating vaccine stock reports, migrating a global health platform to Azure and building an AI assistant that handles more than 5,000 interactions a month.

I work across Python, PostgreSQL, Azure and AWS, from database design and API integration to deployment pipelines. My background in spatial planning and social research shapes how I approach problems in public health and logistics.

## Engineering portfolio

These standalone labs use synthetic inputs to demonstrate design decisions from my work. They contain no client systems. Each README includes commands to reproduce the checks.

| Engineering question | Implementation |
| :--- | :--- |
| [How much work can a spatial index save?](https://github.com/PiotrKrosniak/spatial-postgres-lab) | Compare PostgreSQL execution plans across 250,000 parcels, check the same 100 IDs and test Terraform ingress settings. |
| [What data should reach an LLM?](https://github.com/PiotrKrosniak/bedrock-data-quality) | Python validates inventory records locally. Amazon Bedrock receives only aggregate counts. Terraform scopes model access. |
| [Which activity should a learner see next?](https://github.com/PiotrKrosniak/learning-recommender) | Compare popularity, cosine similarity and truncated SVD with held-out completions. |
| [Can a data pipeline safely replay events?](https://github.com/PiotrKrosniak/learning-events-sql) | Calculate day-seven retention in PostgreSQL while handling duplicates and incomplete observation windows. |
| [How does vehicle capacity change delivery distance?](https://github.com/PiotrKrosniak/capacity-routing-lab) | Merge delivery routes with the Clarke–Wright savings heuristic and verify every stop and load. |
| [How can a media pipeline recover after a timeout?](https://github.com/PiotrKrosniak/media-review-pipeline) | Bind approval to the reviewed inputs and prevent duplicate deliveries after a lost acknowledgement. |
| [How tall is a roof on sloping terrain?](https://github.com/PiotrKrosniak/lidar-roof-heights) | Fit a ground plane and estimate height from classified XYZ samples using NumPy. |
| [Which budget entries need a human reviewer?](https://github.com/PiotrKrosniak/budget-line-classifier) | Explain category decisions, flag ties and reconcile the totals before reporting. |

## CI/CD and infrastructure

- **Terraform** · [Single-model IAM policy](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/infra/main.tf) and [policy tests](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/infra/policy.tftest.hcl)
- **AWS CodeBuild** · [Build specification](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/buildspec.yml) and [release packaging with Python and Terraform checks](https://github.com/PiotrKrosniak/bedrock-data-quality/blob/main/Makefile)
- **GitHub Actions** · [Deployment workflow for AWS Lightsail](https://github.com/PiotrKrosniak/eapro-mdp-tool/blob/HEAD/.github/workflows/main.yml)

## More projects

[Vaccine demand forecasting](https://github.com/PiotrKrosniak/ai4Vaccinations) · [Government expenditure classification](https://github.com/PiotrKrosniak/cofog_classifier-) · [Parcel and terrain viewer](https://github.com/PiotrKrosniak/tous-map)

[Technical articles on Medium](https://medium.com/@piotrkrosniak) · Valencia, Spain
