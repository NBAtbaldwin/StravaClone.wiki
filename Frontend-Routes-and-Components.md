Frontend Routes and Components

## Frontend Routes
My components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Welcome`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/dashboard`
  + `activitiesIndex`
    + `activityIndexItem`
  + `sideBar`
    + `miniProfileComponent`
    + `miniStatsComponent`
+ `/routes`
  + `RoutesIndex`
    + `RouteIndexItem`
+ `/routes/:routeId`
  + `RouteShow`
+ `/routes/new`
  + `RouteBuilder`
+ `/training`
  + `activitiesTable`
+ `/users/:userId`
  + `ProfileComponent`
+ `/Upload`
  + `ActivityForm`
+ `/training/log` (maybe)
  + `WeeklyActivitiesIndex` (maybe)
    + `WeeklyActivitiesIndexItem` (maybe)