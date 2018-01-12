- Double-executing lines of code can be unintuitve/not what you want to happen. Adding support to mock out lines of code through a gutter mechanism can help here.
  - Actually this could easily be done by adding mocking lines in the docstring. Easy!

- Adding the option of unrolling/not unrolling loops can be helpful. For instance I have a while loop that polls for quite some time. Not having this loop unroll ad infinitum would be desirable.

- Lines look to be off for some reason. Like exactly one cell off. Not sure why that is happening.
  - Oh yeah. This is probably because I added a newline somewhere in the code. Perhaps that should trigger the scroll mode to turn off. Or flash a warning to the user that the lines are now off.

- When encountering a while loop, provide for the option of discarding the loop and just unroll its body. Often I'm just interested in a single invocation of it.
  - Concretely I have a while loop which polls for as long as it takes for something to finish. When dealing with this code in an interactive setting, I can execute the cells one by one by hand and wait (i.e. be patient). So I don't need the computer to do that. Add a configurable toggle which blows up while loops.

- It's a huge pain point to have to set up your own notebook each and every time. Sure we should allow for this ability, but offering a single-command-spin-up-a-jupyter-notebook-server-in-your-current-directory-and-open-a-new-notebook-with-the-same-name-as-your-python-file feature would be nice
  - Though spinning up a new jupyter notebook server might have issues with determining which kernel to run. Oh well let's just try it.