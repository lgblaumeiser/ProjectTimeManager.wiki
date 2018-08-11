# Welcome to the ProjectTimeManager wiki!

## Releases

* [Version 1.0](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1) - 2018-08-08

### Upcoming
* [Version 1.1](https://github.com/lgblaumeiser/ProjectTimeManager/wiki/Release-1.1) - tbd

## Installation
* Download the two jars mentioned in the release description
* Run the ptm_rest jar with a simple java -jar ...
* The backend starts on localhost:8080. This is the preconfigured address in the client
* Servername and port can be changed with ${ptm.host} and ${ptm.port} environment variables
* Run the CLI jar with the command you wish
* The data is stored in ${user.home}/.ptm folder

## Command line interface commands
`Usage: java -jar ptm_cli...jar [options] [command] [command options]`
  `Options:`
    `-h, --help`

  `Commands:`
    `add_activity      Define a new activity for bookings`
      `Usage: add_activity [options]`
        `Options:`
        `* -i, --identifier`
            `Unique identifier of the activity (e.g. project number)`
        `* -n, --name`
            `Name of the new activity`

    `list_activities      List all activities available`
      `Usage: list_activities`

    `add_booking      Add a new booking`
      `Usage: add_booking [options]`
        `Options:`
        `* -a, --activity`
            `Activity id of the bookings activity`
          `-c, --comment`
            `Comment on booked time frame`
            `Default: <empty string>`
          `-d, --day`
            `Optional day for booking`
            `Default: <today>`
          `-e, --endtime`
            `End time of the booked time frame`
        `* -s, --starttime`
            `Start time of the booked time frame`
        `* -u, --user`
            `User for which time frame is booked`

    `delete_booking      Delete an existing booking`
      `Usage: delete_booking [options]`
        `Options:`
        `* -b, --booking`
            `Booking id of the booking to end`

    `end_booking      Add an end time to an existing booking`
      `Usage: end_booking [options]`
        `Options:`
        `* -b, --booking`
            `Booking id of the booking to end`
        `* -e, --endtime`
            `End time of the booking`

    `list_bookings      List all bookings of a day`
      `Usage: list_bookings [options]`
        `Options:`
          `-d, --day`
            `Optional day for bookings`
            `Default: <today>`

    `hour_analysis      Run an hour anaylsis for a month`
      `Usage: hour_analysis [options]`
        `Options:`
          `-m, --month`
            `Optional day for booking`
            `Default: <current month>`

    `project_analysis      Run an projects anaylsis for a monthor a day`
      `Usage: project_analysis [options]`
        `Options:`
          `-d, --day`
            `Day for project analysis`
          `-m, --month`
            `Month for the hour analysis`
            `Default: <current month>`

