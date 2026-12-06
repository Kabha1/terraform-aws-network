# network module

Builds a VPC with public and private subnets in several Availability Zones, an internet gateway, and one route table for public subnets and one for private subnets.

## Inputs

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `name` | `string` | none (required) | Name tag prefix for every resource |
| `vpc_cidr` | `string` | none (required) | The address range of the whole VPC. Must be a /16, for example `10.0.0.0/16` |
| `subnets` | `map(object({ number = number, az = string, public = bool }))` | public-a, public-b, private-a, private-b in eu-central-1a and 1b | One entry per subnet: its number inside the VPC, its AZ (must be in eu-central-1), and whether it is public |

## Outputs

| Name | Description |
|------|-------------|
| `vpc_id` | The VPC ID |
| `public_subnets` | Public subnets: name => subnet ID |
| `private_subnets` | Private subnets: name => subnet ID |

## Example

```hcl
module "network" {
  source = "github.com/Kabha1/terraform-aws-network?ref=v1.0.0"

  name     = "mohammed-dev"
  vpc_cidr = "10.10.0.0/16"
}
```
