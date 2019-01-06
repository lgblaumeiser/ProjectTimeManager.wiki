# Welcome to the ProjectTimeManager wiki!

## Releases

* [Version 1.0](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1) - 2018-08-08
* [Version 1.1](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.1) - 2018-08-12
* [Version 1.2](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.2) - 2018-08-31
* [Version 1.3](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.3) - 2018-12-03
* [Version 1.4](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.4) - 2019-01-02

## Installation

* Prerequisite: You need a docker and docker-compose installed in a quite recent version
* Download the ptm_1.4.zip file from the release page above and unzip it to a folder
* Go inside the folder and run the install.sh script, the script will copy the files to an installation folder, and, if selected, restores the data using the restore feature
* You need to re-source your shell, to ensure all variables are reset properly
* Since Version 1.4, the command line interface requires a Java 9+ installed, because methods are used that came with this version

## The HTML overview app

The overview app can be reached under http://localhost:27727/overview to show the booking data for today. If you want to see the data of a prior day, use http://localhost:27727/overview/yyyy-MM-dd. The url depends on the server where you have started the backend, here assumed the localhost and of course on the port you selected, here the standard port of the docker_compose deployment.

The HTML overview app shows the booking data of the selected day and runs the project analysis on the day. In addition, the app shows the Project and Hour Analysis of the month and lists all activities. There is no interaction with the shown data, it is read only information.

## Command line interface commands

> Usage: ptm [options] [command] [command options]
>   Options:
>     -h, --help
>
>   Commands:
>     add_activity(aa)      Define a new activity for bookings
>       Usage: add_activity(aa) [options]
>         Options:
>         * -i, --identifier
>             Project identifier of the activity
>         * -n, --name
>             Name of the new activity
>
>     change_activity(ca)      Change an existing activity for bookings
>       Usage: change_activity(ca) [options]
>         Options:
>         * -a, --activity
>             Id of activity to change
>           -i, --identifier
>             Change the project identifier of the activity
>           -n, --name
>             New name of the activity
>           --hidden
>             Hide the activity
>           --visible
>             Make activity visible, if hidden
>
>     list_activities(la)      List all activities available
>       Usage: list_activities(la)
>
>     add_booking(ab)      Add a new booking
>       Usage: add_booking(ab) [options]
>         Options:
>           -d, --day
>             Optional day for booking, either a iso date format or -<days>
>             Default: <today>
>           -u, --user
>             User for which time frame is booked
>             Default: <current user>
>         * -a, --activity
>             Activity id of the bookings activity
>         * -s, --starttime
>             Start time of the booked time frame
>           -e, --endtime
>             End time of the booked time frame
>           -c, --comment
>             Comment on booked time frame
>
>     delete_booking(db)      Delete an existing booking
>       Usage: delete_booking(db) [options]
>         Options:
>         * -b, --booking
>             Booking id of the booking to end
>
>     change_booking(cb)      Changes properties of an existing booking
>       Usage: change_booking(cb) [options]
>         Options:
>         * -b, --booking
>             Booking id of the booking to end
>           -s, --starttime
>             Start time of the booked time frame
>           -e, --endtime
>             End time of the booked time frame
>           -a, --activity
>             Activity id of the bookings activity
>           -c, --comment
>             Comment on booked time frame
>
>     add_break(br)      Add a break to an existing booking
>       Usage: add_break(br) [options]
>         Options:
>         * -b, --booking
>             Booking id of the booking to end
>         * -s, --starts-at
>             Insert break at the given time
>           -l, --length
>             Length of the break
>             Default: 30 minutes
>
>     list_bookings(lb)      List all bookings of a day
>       Usage: list_bookings(lb) [options]
>         Options:
>           -d, --day
>             Optional day for bookings, either a iso date format or -<days>
>             Default: <today>
>
>     hour_analysis(ha)      Run an hour analysis for a month
>       Usage: hour_analysis(ha) [options]
>         Options:
>           -m, --month
>             Optional day for booking
>             Default: <current month>
>           -w, --week
>             Day in week for project analysis
>
>     project_analysis(pa)      Run an projects anaylsis for a month or a day
>       Usage: project_analysis(pa) [options]
>         Options:
>           -d, --day
>             Day for project analysis, either a iso date format or -<days>
>           -m, --month
>             Month for the hour analysis
>             Default: <current month>
>           -w, --week
>             Day in week for project analysis
>
>     backend      Boot the backend, requires an existing docker-compose installation in version 1.22.0 or higher
>       Usage: backend [options]
>         Options:
>           --start
>             Start the backend
>           --status
>             Check status of the backend
>           --stop
>             Stop the backend
>
>     backup      backup all bookings and activities into zip file
>       Usage: backup [options]
>         Options:
>         * -z, --zipfile
>             Name of zipfile to store the data
>
>     restore      backup all bookings and activities into zip file
>       Usage: restore [options]
>         Options:
>         * -z, --zipfile
>             Name of zipfile to store the data
>
>     licenses      show license information for cli and backend
>       Usage: licenses
