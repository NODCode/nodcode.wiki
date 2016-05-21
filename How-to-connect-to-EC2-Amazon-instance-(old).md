Connect to Instance **from** **Linux** Using SSH:

1) Change directory to the location of the private_key_file. (I will send you private_key_file personally) <br>
2) Use the chmod command to make sure your private key file isn't publicly viewable.<br>
`chmod 400 keypair_for_nodcode.pem` <br>
3) Use the ssh command to connect to the instance.<br>
`ssh -i keypair_for_nodcode.pem ubuntu@ec2-52-34-160-248.us-west-2.compute.amazonaws.com`<br>
4) Enter yes.<br> <br>

Connecting to Instance **from Windows** Using PuTTY:
Follow the instuction: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html

