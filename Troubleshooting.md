# Troubleshooting

there are likely times when running this tool and you will get errors in the report

![Troubleshooting](https://github.com/jamf/Jamf-Environment-Test/blob/master/images/Troubleshooting.png)

here we have a url that is not contactable.
This can be due to a number of reasons.

The url may be down, if so its worth checking for any outages on Apple's status pages <br/>
[Apple Support Status](https://www.apple.com/au/support/systemstatus/) <br/>
[Apple System Status](https://developer.apple.com/system-status/) <br/>

However more likely there is something on the network the device is own that is preventing communication

something that is recommended is to run the tool multiple times, there may have been a small drop out that occurred on the device at the time of the check. If you run the tool multiple times or on multiple machines and have the same result then you should work with the networking team to resolve the communication issue.

If you receive a message like this:

![Unexpected Cert](https://github.com/jamf/Jamf-Environment-Test/blob/master/images/Unexpected.png)

or 

![Unreadable Cert](https://github.com/jamf/Jamf-Environment-Test/blob/master/images/Unreadable.png)

then what is likely occurring is there is SSL or packet inspection occurring within your network for these urls in which you will have to work with your networking and security team to bypass inspection for these Apple urls

Once again if you recieve any of these red error messages it is prudent to re-run the tool to confirm you are getting consistent results