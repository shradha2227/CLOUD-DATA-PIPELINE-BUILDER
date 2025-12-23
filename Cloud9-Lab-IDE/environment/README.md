## Overview
This project demonstrates the design and implementation of an end-to-end cloud-based data pipeline using AWS services. The pipeline ingests web server clickstream logs, processes and analyzes user behavior, and generates insights using AWS CloudWatch Logs Insights and dashboards.

The project was completed as part of a Cloud Computing coursework and focuses on log ingestion, monitoring, analysis, and cost-efficient cloud architecture.

---

## Architecture & Workflow
- Web application hosted on an EC2 instance
- Apache HTTP server generates access logs
- Logs are converted to structured JSON format
- CloudWatch Agent ships logs to Amazon CloudWatch
- CloudWatch Logs Insights is used for querying and analysis
- Dashboards visualize traffic, purchases, and geolocation trends
- Logs are archived to Amazon S3 for future analysis

---

## Technologies Used
- AWS EC2
- AWS Cloud9
- Amazon CloudWatch & CloudWatch Logs Insights
- Amazon S3
- Apache HTTP Server
- Python
- Linux (Amazon EC2)

---
