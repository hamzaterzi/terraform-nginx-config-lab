# Terraform AWS Nginx Config Lab

This project provisions an EC2 instance on AWS and configures Nginx using Terraform and `user_data`.

## What this project does

- Creates a Security Group allowing SSH (22) and HTTP (80)
- Launches an EC2 instance on Amazon Linux 2023
- Installs Nginx automatically with `user_data`
- Writes a custom Nginx configuration file to `/etc/nginx/conf.d/terraform.conf`
- Deploys a custom HTML page
- Serves the page over HTTP

## Technologies

- Terraform
- AWS EC2
- AWS Security Groups
- Amazon Linux 2023
- Nginx
- user_data

## Nginx concepts practiced

- listen 80
- server_name
- root
- index
- location /
- try_files

## Result

The instance serves a custom page using a custom Nginx configuration.

![Nginx Config Screenshot](images/nginx-config.jpeg)

## Outputs

- Instance ID
- Public IP address

## Notes

This lab demonstrates infrastructure provisioning combined with basic web server configuration management using Terraform.
