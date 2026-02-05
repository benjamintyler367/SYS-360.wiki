1. launch aws through the module on canvas

2. go into details and copy it

3. go to `~/.aws/credentials` and paste that in there

4. to launch an instance get the ami of the type you want first. heres an example command of me launching 1 amazon linux ec2 instance in my security group

`aws ec2 run-instances --image-id ami-06b5375e3af24939c --count 1 --instance-type t3.micro --key-name benjamin_t_1-2 --security-groups Benjamin_1-2_SG_us-east-1 --region us-east-1`

