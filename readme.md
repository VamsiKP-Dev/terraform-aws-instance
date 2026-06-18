# Terraform AWS Instance

## Resources
* EC2 Instance

## Inputs
* project (Required) - User should pass their project name (String)
* environment (Required) - User should pass the environment of their infra (string)
* component (Reuired) - User should pass the component they are creating infra for (string)
* instance_type (Optional) - User should pass the instance type they need. Default is t3.micro. users can pass either t3.miro or t3.small or t3.medium
* sg_ids (Required) - User should pass the SG IDs they want to assosiate with the instance (list)
* ec2_tags (Optional) - User can pass the extra tags they can add to the instance (map)

## Outputs
* public_ip - Public IP of the instance created
* private_ip - Private IP of the instace created