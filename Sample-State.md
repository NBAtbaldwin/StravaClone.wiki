# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'FitnessFrank14',
        workoutIds: [24, 10],
        routeIds: [],
        imageUrl: http://www.example.com/96
      }
      2: {
        id: 2,
        username: 'deadlift_debbie87',
        workoutIds: [],
        routeIds: [],
        imageUrl: http://www.example.com/27
      }
      3: {
        id: 3,
        username: 'CrossFitCalvin32',
        workoutIds: [],
        routeIds: [],
        imageUrl: http://www.example.com/39
      }
    },
    routes: {
      100: {
        id: 100,
        ownerId: 2,
        title:
        type:
        distance:
        elevationGain:
        coordinates: [],
        description:
      },
      100: {
        id: 100,
        ownerId: 2,
        title:
        type:
        distance:
        elevationGain:
        coordinates: [],
        description:
      },
    },
    workouts: {
      24: {
        id: 24,
        ownerId: 1
        title: "my first run"
        duration: 30
        elevationGain: 200
        distance: 4
        sport: "run"
        description: ""
        date: 
      },
      26: {
        id: 26,
        ownerId: 1
        title: "my second run"
        duration: 40
        elevationGain: 300
        distance: 5
        sport: "run"
        description: ""
        date:
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    etc
  },
  session: { currentUserId: 25 }
}
```