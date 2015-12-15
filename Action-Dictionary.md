```javascript
{
  "set": {
    "context::key_a":"b",
    "context::key_b":null,
    "scene::current":"chapter2_scene2" // change scene
  },
  "add": {
    "context::key_c":2 // add context::key_c with 2, will force transform to number
    "context::key_d":"${context::key_e}" // add context::key_d with context::key_e as number
  }
}
```