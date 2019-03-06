# How to automatically stop an AWS instance (EC2 type) when it is not in use?

1. Login to the AWS Console (make sure you have all the necesarry permissions!)

2. Search for "Alarms" in the left side bar > Click "Create Alarm" in the central Panel

3. Select a  list of available metrics by clickling on the corresponding Panel  > then choose "EC2" > choose "Per Instance Metric" 

4. Choose a sensible metric and  (Play with the graphs...) > adjust the time interval to at least 10-15 minutes > Confirm with "Select metric"

5. Fill out "Additional Settings" and "Alarm Details" in a thoughtful way ("Treat missing data as" is really important!)

6. In the "Action" section, you  (optionally) create an notification >  Add an EC2 Action and  choose "Stop this instance" 

7. Finish with "Create Alarm" > Check if everything Looks OK!