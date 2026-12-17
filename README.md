# terraform-aws-network

A reusable **Terraform module** that builds the network layer for an AWS
environment in `eu-central-1` (Frankfurt):

- a **VPC** (a `/16` address range)
- **public and private subnets** spread over several Availability Zones
- an **internet gateway**
- a **public route table** (with a `0.0.0.0/0` route to the internet gateway) and a **private route table**
- every subnet attached to the right route table automatically

Everything is driven by one `subnets` map, so adding a subnet is one line,
not a new resource block.

## How it works

```text
                VPC  10.x.0.0/16
   ┌────────────────────────┬────────────────────────┐
   │ eu-central-1a          │ eu-central-1b          │
   │  public-a   10.x.1.0/24│  public-b   10.x.2.0/24│ ──► public route table ──► internet gateway ──► internet
   │  private-a 10.x.11.0/24│  private-b 10.x.12.0/24│ ──► private route table (no internet route)
   └────────────────────────┴────────────────────────┘
```

- `for_each` over `var.subnets` creates one `aws_subnet` per entry.
- Each subnet's range is computed with `cidrsubnet(vpc_cidr, 8, number)`, so
  `number = 1` in `10.10.0.0/16` becomes `10.10.1.0/24`.
- A second `for_each` associates each subnet with the public or the private
  route table, based on its `public` flag.
- **Input validation** stops a bad plan early: `vpc_cidr` must be a valid
  `/16`, and every subnet's AZ must be in `eu-central-1`.

## Usage

```hcl
module "network" {
  source = "github.com/Kabha1/terraform-aws-network?ref=v1.1.0"

  name     = "mohammed-dev"
  vpc_cidr = "10.10.0.0/16"
}

output "public_subnet_ids" {
  value = values(module.network.public_subnets)
}
```

Custom subnets:

```hcl
module "network" {
  source = "github.com/Kabha1/terraform-aws-network?ref=v1.1.0"

  name     = "mohammed-dev"
  vpc_cidr = "10.10.0.0/16"
  subnets = {
    web-a = { number = 1, az = "eu-central-1a", public = true }
    web-b = { number = 2, az = "eu-central-1b", public = true }
    db-a  = { number = 21, az = "eu-central-1a", public = false }
    db-b  = { number = 22, az = "eu-central-1b", public = false }
  }
}
```

Then:

```bash
terraform init
terraform plan
terraform apply
```

## Inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | required | Name tag prefix for every resource |
| `vpc_cidr` | `string` | required | Address range of the whole VPC. Must be a `/16`, for example `10.0.0.0/16` |
| `subnets` | `map(object({ number = number, az = string, public = bool }))` | `public-a`, `public-b`, `private-a`, `private-b` in `eu-central-1a` and `1b` | One entry per subnet: its number inside the VPC, its AZ (must be in `eu-central-1`), and whether it is public |

## Outputs

| Name | Description |
| --- | --- |
| `vpc_id` | The VPC ID |
| `vpc_cidr` | The VPC's address range |
| `public_subnets` | Public subnets: name => subnet ID |
| `private_subnets` | Private subnets: name => subnet ID |

## Notes

- The private subnets have **no NAT gateway**, so they have no outbound
  internet access. That keeps the module free to run; add a NAT gateway if
  private instances need to download updates.
- Versions are tagged: `v1.0.0`, `v1.1.0` (adds the `vpc_cidr` output). Pin
  `?ref=` to a tag so changes here never surprise an environment that uses
  the module.

## Files

| File | What's in it |
| --- | --- |
| [main.tf](main.tf) | VPC, subnets, internet gateway, route tables and associations |
| [variables.tf](variables.tf) | Inputs and their validation rules |
| [outputs.tf](outputs.tf) | Values other configurations can use |

## Author

Mohammed Kabha

- GitHub: <https://github.com/Kabha1>
- LinkedIn: <https://www.linkedin.com/in/muhammad-kabha-7b0a19421>
