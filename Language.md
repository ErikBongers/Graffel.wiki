The language of graffel has the following syntax structure.

```
timeline
{ //main block, belonging to the timeline
  { 
   //first inner block
  }
  {
  //another inner block
  }
  inner_timeline
  {
  //another inner block with it's own timeline
  }
}
```
In graffel a new line is considered white space, thus, a whole program can be written in one line of split over multiple lines.
