Some things you want to configure that aren't done automatically:

1. Set up automated backups. There is no backup enabled automatically, so unless you explicitly set them up, you will be disappointed to find that you don't have a backup when something goes wrong.

1. Take some time to verify disk space usage for the apps.
   
   You need local disk space for stuff between download completion and cloudplow moving things into the cloud.  If you don't set cloudplow's upload thresholds and Nzbget's "stop downloading" disk space threshold to meaningful values for your situation, you can get into a situation where cloudplow's not uploading because that threshold hasn't been met and nzbget has stopped because it's threshold has been met and every grinds to a halt.  Alternatively, nzbget just keeps going and runs your disk out of space.

   You also need a bunch of disk space for the automated backup that you just set up to succeed, so be sure to take that into account.

1. Spend some time working with the system before you start customizing.  A **lot** of the problems that come up on the discord are caused by new users rushing ahead to install All The Things and customize the system to upload to a bunch of teamdrives with service accounts and install four copies of Radarr and the like.  Slow down.  Learn how the thing works, and then make changes in a controlled manner.

   None of these apps or scripts are sentient, so if they are not doing what you expect, it's almost certainly a configuration issue.

1. Take time to go through some Youtube or other tutorials about:

   1. JSON [many config files are written in JSON, so you need to have a grounding in how JSON works before editing them]

   1. YAML [many config files are written in YAML, so you need to have a grounding in how YAML works before editing them]

   1. Docker [Nearly everything is running as a Docker container, so it's helpful to have at least a nodding familiarity with how that works]

