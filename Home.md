# Welcome to the ProjectTimeManager wiki!

## Releases

* [Version 1.0](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1) - 2018-08-08
* [Version 1.1](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.1) - 2018-08-12

## Installation

* Prerequisite: You need a docker and docker-compose installed in a quite recent version
* Download the ptm_1.1.0.zip file from the release page above and unzip it to a folder
* Go inside the folder and run the Docker build with 'sudo docker build -t "de.lgblaumeiser/ptm" .' The backend starts on localhost:27727.
* Add the folder to your bin or run the tool from the folder, in which you unzipped it.
* If you had old data written in version 1.0 please copy the conversion script into the data folder and run it.
* The data is stored in /var/lib/docker/volumes/*_PTMDataStore.

## Command line interface commands

Usage: <main class> [options] [command] [command options]

  Options:

    -h, --help

  Commands:

    add_activity(aa)      Define a new activity for bookings
      Usage: add_activity(aa) [options]
        Options:
        * -i, --identifier
            Unique identifier of the activity (e.g. project number)
        * -n, --name
            Name of the new activity

    list_activities(la)      List all activities available
      Usage: list_activities(la)

    add_booking(ab)      Add a new booking
      Usage: add_booking(ab) [options]
        Options:
        * -a, --activity
            Activity id of the bookings activity
          -c, --comment
            Comment on booked time frame
            Default: <empty string>
          -d, --day
            Optional day for booking
            Default: <today>
          -e, --endtime
            End time of the booked time frame
            Default: none
        * -s, --starttime
            Start time of the booked time frame
        * -u, --user
            User for which time frame is booked

    delete_booking(db)      Delete an existing booking
      Usage: delete_booking(db) [options]
        Options:
        * -b, --booking
            Booking id of the booking to end

    end_booking(eb)      Add an end time to an existing booking
      Usage: end_booking(eb) [options]
        Options:
        * -b, --booking
            Booking id of the booking to end
        * -e, --endtime
            End time of the booking

    list_bookings(lb)      List all bookings of a day
      Usage: list_bookings(lb) [options]
        Options:
          -d, --day
            Optional day for bookings
            Default: <today>

    hour_analysis(ha)      Run an hour analysis for a month
      Usage: hour_analysis(ha) [options]
        Options:
          -m, --month
            Optional day for booking
            Default: <current month>

    project_analysis(pa)      Run an projects anaylsis for a monthor a day
      Usage: project_analysis(pa) [options]
        Options:
          -d, --day
            Day for project analysis
          -m, --month
            Month for the hour analysis
            Default: <current month>

    ptm      Boot the backend, requires an existing docker-compose 
            installation in version 1.22.0 or higher
      Usage: ptm [options]
        Options:
          --start
            Start the backend
          --status
            Check status of the backend
          --stop
            Stop the backend
