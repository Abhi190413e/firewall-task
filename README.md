# firewall-task
configuring a command line uncomplicated firewall in kali linux 
Enable UFW with `sudo ufw enable`, then list current rules using `sudo ufw status verbose`. Block Telnet traffic by running `sudo ufw deny 23/tcp`, and test by trying `telnet 127.0.0.1 23` (it should fail). Allow SSH with `sudo ufw allow 22/tcp` to ensure remote access remains available. When done, remove the test rule using `sudo ufw delete deny 23/tcp`. UFW filters inbound and outbound traffic based on rules, blocking unwanted connections and allowing safe ones to improve system security.
