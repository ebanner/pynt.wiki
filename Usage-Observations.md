- Double-executing lines of code can be unintuitve/not what you want to happen. Adding support to mock out lines of code through a gutter mechanism can help here.
  - Actually this could easily be done by adding mocking lines in the docstring. Easy!

- Adding the option of unrolling/not unrolling loops can be helpful. For instance I have a while loop that polls for quite some time. Not having this loop unroll ad infinitum would be desirable.

- Lines look to be off for some reason. Like exactly one cell off. Not sure why that is happening.
  - Oh yeah. This is probably because I added a newline somewhere in the code. Perhaps that should trigger the scroll mode to turn off. Or flash a warning to the user that the lines are now off.