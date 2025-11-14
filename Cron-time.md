This realistically doesn't need to be interfered with, but if you want to, you can use this

Cron time is used to set when the workflow runs, found in pfp.yml on the first few lines

It should look like "00 0 0 0", which means that it runs every day at midnight

To change this, you should change the first two numbers to different ones e.g. 30 0 0 0 will run the program at half past midnight

Keep in mind that this is not an exact science because GitHub has some delays and the workflow also takes a few minutes to run