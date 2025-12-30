# Launch instance in Public 1A
aws ec2 run-instances --image-id ami-068c0051b15cdb816 --instance-type t2.micro --security-group-ids sg-0ac13694307aca6a0 --subnet-id subnet-06f20e3875459eaef --key-name aws-labs --user-data file://user-data-subnet-id.txt


# Launch instance in Public 1B
aws ec2 run-instances --image-id ami-068c0051b15cdb816 --instance-type t2.micro --security-group-ids sg-0ac13694307aca6a0 --subnet-id subnet-0daf7d6b8bec70bd5 --key-name aws-labs --user-data file://user-data-subnet-id.txt

# Launch instance in Private 1B

aws ec2 run-instances --image-id ami-068c0051b15cdb816 --instance-type t2.micro --security-group-ids sg-0ac13694307aca6a0 --subnet-id subnet-08616024c941b868a --key-name aws-labs --user-data file://user-data-subnet-id.txt

# Terminate instances

aws ec2 terminate-instances --instance-ids i-088b153cb7b7243d1 i-01898f4d70369884f i-0cadab31f6378c59f