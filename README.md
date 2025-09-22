# oddball-code-challenge-repo-1758567098336-bergman-devops

# Coding Challenge

## Problem Description
Hi Josh, thank you for applying for the Devops position. This challenge is designed to test your skills at an intermediate level. You will be working with Rust to deploy a simple web application on AWS using Terraform for infrastructure as code.

## Requirements
1. Review the provided Rust application code and identify any intentional bugs.
2. Modify the Terraform configuration file to properly set up an AWS EC2 instance that runs the Rust application.
3. Ensure you can build and run the application locally, and document the steps to deploy it on AWS using Terraform.

## Technical Specifications  
- Use Rust programming language for the application.
- Use Terraform to manage AWS infrastructure.
- The application should be able to handle basic HTTP requests.
- You have 90 minutes to complete the challenge.
- Ensure the code follows best practices for Rust and Terraform.

## Starter Files

### File 1: `main.rs`
```rust
use std::net::{TcpListener, TcpStream};
use std::io::{Read, Write};

fn handle_client(mut stream: TcpStream) {
    let mut buffer = [0; 1024];
    stream.read(&mut buffer).unwrap();
    let response = "HTTP/1.1 200 OK\r\n\r\nHello from Rust!";
    stream.write(response.as_bytes()).unwrap();
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    for stream in listener.incoming() {
        let stream = stream.unwrap();
        handle_client(stream);
    }
}
```

### File 2: `main.tf`  
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "rust_app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  user_data = <<-EOF
              #!/bin/bash
              cd /home/ec2-user
              cargo run
              EOF

  tags = {
    Name = "RustAppInstance"
  }
}
```

### File 3: `variables.tf` (if applicable)
```hcl
variable "region" {
  description = "The AWS region to deploy the resources"
  default     = "us-east-1"
}

variable "instance_type" {
  description = "The type of instance to use"
  default     = "t2.micro"
}
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness: The application should run without errors and return the expected response.
- Infrastructure: The Terraform script should correctly set up an EC2 instance.
- Documentation: Clear instructions on how to build and deploy the application.
- Code Quality: Follow Rust and Terraform best practices.

## Submission Instructions
Please submit your completed Rust application and Terraform files in a ZIP format. Include a README file with instructions on how to run the application locally and how to deploy it on AWS.