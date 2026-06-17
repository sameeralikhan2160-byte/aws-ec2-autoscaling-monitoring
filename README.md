# EC2 Auto Scaling with ALB, CloudWatch & SNS

I wanted to go beyond just spinning up an EC2 instance and actually build something that reacts on its own — scales up when traffic/load increases, scales back down when it doesn't need the extra capacity, and tells me when it does either of those things. This project is that: an Apache web server running on Auto Scaling, sitting behind a Load Balancer, watched by CloudWatch, with email alerts through SNS.

Everything below is built and tested in my own AWS account (ap-south-1, Mumbai), not just configured and left untested — I stress-tested an instance and watched it scale in real time, screenshots included.

## Architecture

![Architecture Diagram](architecture.png)

Traffic hits the ALB, the ALB spreads it across whichever EC2 instances are currently running in the Auto Scaling Group, CloudWatch keeps an eye on CPU usage across the group, and once it crosses a threshold in either direction, an alarm fires — which both adjusts the instance count and sends me an email through SNS.

## Building it

I started with one EC2 instance and gave it a simple user-data script on launch so it installs and starts Apache automatically, no manual SSH setup needed:

![EC2 user data script](screenshots/00-ec2-userdata-script.png)

Once that instance was working the way I wanted, I created a custom AMI from it (`mum-img`) so any new instance the Auto Scaling Group launches comes up already running Apache. From there:

- Made a Launch Template (`mum-template`) pointing to that AMI
- Created the Auto Scaling Group (`webserver-asg`) — min 3, desired 3, max 6, spread across `ap-south-1a`, `ap-south-1b`, and `ap-south-1c`
- Attached an Application Load Balancer (`asg-lb`) so the ASG isn't just launching instances, it's actually serving balanced traffic
- Set up two CloudWatch alarms on the group's average CPU: one for when it climbs past 70%, one for when it drops to 30% or below
- Wired each alarm to a scaling policy — add 1 instance on the high-CPU alarm, remove 1 on the low-CPU one, with a 5-minute cooldown so it doesn't overreact
- Created an SNS topic (`asg-sns`) and subscribed my email, so every launch, termination, and alarm state change lands in my inbox

I deliberately kept this in the default VPC rather than building custom networking — the point of this project was scaling behavior and monitoring, not VPC design (I've already got a separate project for that).

## Did it actually scale? Testing it

Configuring an alarm is easy. Trusting that it works without checking is a bad habit, so I forced the issue — installed `stress` on one of the running instances and loaded its CPU on purpose:

```bash
sudo yum install stress -y
stress --cpu 10 -t 600
```

![Stress test running](screenshots/04-stress-test-terminal.png)

Within a few minutes, CPU on that instance climbed well past the 70% threshold:

![CPU utilization climbing](screenshots/05-cpu-utilization-graph.png)

That crossed the `Highcpu-usage` alarm threshold, which I could see flip state in the console:

![CloudWatch alarms](screenshots/03-cloudwatch-alarms.png)

And to confirm the load balancer is actually balancing and not just sitting in front of one instance, I hit the ALB endpoint a few times in a row and got responses from different instances behind it:

![ALB response from instance 1](screenshots/06-alb-test-instance-1.png)
![ALB response from instance 2](screenshots/07-alb-test-instance-2.png)

On top of all that, SNS emailed me for every scale-out, scale-in, and alarm transition during testing, so the alerting side checks out too.

## Scaling policy details

- **Scale-out:** triggered by `Highcpu-usage`, CPU > 70% sustained for 60 seconds → adds 1 instance, then waits 300 seconds before evaluating again
- **Scale-in:** triggered by `Lowcpu-usage`, CPU ≤ 30% sustained for 60 seconds → removes 1 instance, then waits 300 seconds

## Auto Scaling Group setup

![ASG configuration](screenshots/01-asg-configuration.png)
![Scaling policies](screenshots/02-scaling-policies.png)

## What this used

EC2 (t3.micro), a custom AMI, Launch Templates, Auto Scaling Groups, an Application Load Balancer, CloudWatch metrics + alarms, SNS, and `stress` for generating real load to test against.

## What I'd add next

- Move this whole setup into Terraform instead of clicking through the console
- Switch from Simple Scaling to Target Tracking for smoother scaling behavior
- Build a CloudWatch dashboard instead of checking individual alarms and graphs
- Add HTTPS on the ALB with an ACM cert
- Send alerts to Slack as well as email
- Put it behind a CI/CD pipeline so AMI/Launch Template updates aren't manual

## Author

**Sameer Khan** — learning AWS and DevOps from the ground up, currently prepping for the AWS Certified Cloud Practitioner exam.
