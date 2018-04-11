Inevitably you will run into an error in pynt. If you want to figure out for yourself what the problem is then follow this recipe. Along the way you might learn about debugging emacs packages in general.

## First line of defense: Logging

Run the following function.

```
M-x pynt-toggle-debug
```

This will enable pynt logging as well as EIN logging.

Open the `*Messages*`, `*ein:log-all*` and `*ein:jupyter-server*` buffers and then run do the thing that causes the bug. pynt logging goes to the first buffer, EIN logging goes to the second buffer, and jupyter notebook server output goes to the last buffer.

![Imgur](https://i.imgur.com/PfvVLPu.png)

pynt logging statements currently go to the `*Messages*` buffer while the EIN logging messages go to the `*ein:log-all*` and `*ein:jupyter-server*` buffers.

# Second line of defense: Debugging

If you can't discern the problem from inspect either the pynt logs or EIN logs then you can use the emacs debugger. Here are the steps you would go through for that.

1. `M-x toggle-debug-on-error` so you can find out which function is causing the error.
2. `M-x describe-function RET <function>` and then click on the link to the source.
3. `M-x eval-defun` and supply the universal keyword argument.
4. Call the function again to enter into edebug. Do `edebug-step-mode` (bound to `s` in spacemacs) enough times to get to the error. Hopefully you now know why the problem arose.

# What can go wrong?

- Errors pop up

For example, insert `(/ 1 0)` into the body of an elisp function. Evaluate it.
Call it. You will get "Arithmetic Error" in displayed in the echo area.

# What to do?

Well just from the error message you do not know what function this error
occurred in. It could have occurred anywhere as the result of a complicated
chain of function calls. To figure out where it is called do

```elisp
M-x toggle-debug-on-error
```

You will get the following message.

```
Debug on Error enabled globally
```

The next time you call the function here is what happens.

```
Debugger entered--Lisp error: (arith-error)
  /(1 0)
  (save-current-buffer (set-buffer (ein:notebooklist-get-buffer url-or-port)) (setq pynt-pop-up-notebook pop-up-notebook) (/ 1 0) (ein:notebooklist-new-notebook url-or-port (ein:get-kernelspec url-or-port pynt-kernelspec) (string-trim-right nb-dir "/") 'pynt-setup-notebook))
  (let* ((nb-dir (replace-regexp-in-string (or ein:jupyter-default-notebook-directory (expand-file-name "~/")) "" default-directory))) (save-current-buffer (set-buffer (ein:notebooklist-get-buffer url-or-port)) (setq pynt-pop-up-notebook pop-up-notebook) (/ 1 0) (ein:notebooklist-new-notebook url-or-port (ein:get-kernelspec url-or-port pynt-kernelspec) (string-trim-right nb-dir "/") 'pynt-setup-notebook)))
  (let* ((--cl-var-- (ein:jupyter-server-conn-info)) (url-or-port (nth 0 --cl-var--)) (token (nth 1 --cl-var--))) (let* ((nb-dir (replace-regexp-in-string (or ein:jupyter-default-notebook-directory (expand-file-name "~/")) "" default-directory))) (save-current-buffer (set-buffer (ein:notebooklist-get-buffer url-or-port)) (setq pynt-pop-up-notebook pop-up-notebook) (/ 1 0) (ein:notebooklist-new-notebook url-or-port (ein:get-kernelspec url-or-port pynt-kernelspec) (string-trim-right nb-dir "/") 'pynt-setup-notebook))))
  pynt-new-notebook()
  funcall-interactively(pynt-new-notebook)
  call-interactively(pynt-new-notebook record nil)
  command-execute(pynt-new-notebook record)
  helm-M-x(nil #("pynt-new-notebook" 0 17 (match-part "pynt-new-notebook")))
  funcall-interactively(helm-M-x nil #("pynt-new-notebook" 0 17 (match-part "pynt-new-notebook")))
  call-interactively(helm-M-x nil nil)
  command-execute(helm-M-x)
```

In this case it is easy to see what is going on. Sometimes it's not. What I do
most often when I am debugging code is find the outer-most function that I can
get ahold of. Honestly it's about understanding the function more than anything.
For instance the function `ein:notebooklist-new-notebook` is a function I have
stepped through before. It calls the function `ein:query-singleton-ajax`. I
never quite got this deep because it was probably not the case that the error in
my code was at this low of a level. It was possible but not too likely.

In any event what I would do next is cursor over to the function
`pynt-new-notebook` and do a `eval-defun` and supply the universal prefix
argument (i.e. `C-u`). In the messages area here is what it says.

```
Edebug: pynt-new-notebook
```

At this point the next time you call the function you will be popped into edebug
mode. I usually only ever do three things in edebug mode:

1. `edebug-step-mode` with `s`
2. `edebug-eval-last-sexp` with `C-x C-e`
3. `edebug-step-in` with `i`

In that order of frequency. `edebug-step-mode` will step over the next sexp and
print the value in the echo area. I use `edebug-eval-last-sexp` when I want to
re-evaluate or when I want to jump around and evaluate something else (e.g.
function arguments). I use `edebug-step-in` when I want to go into a function.
`edebug-step-in` is the least used of the three because I often know what
function I want to debug so I drop a breakpoint in there and don't need to go up
or down the call stack. But it is useful from time-to-time.

We can hit `edebug-step-mode` enough times until we get to the `(/ 1 0)` line
and see that an exception is raised.

# What goes wrong?

Sometimes you get lucky and you will get an error that pops up right away along
with the function.

# What?

1. Do `SPC h d k <keystroke sequence>` (i.e. `describe-key`)
2. Do `SPC h d f <function name>` (i.e. `describe-function`)
3. Do `C-u M-<return> e f` (i.e. `eval-defun`)
4. Run the command again that caused the error
5. Step through the execution with `s` until I get to the error
  1. Possibly hit `i` if I want to step into a sub-call
  
# Upshot?

Using this recipe I am able to solve almost all the bugs I run into.

# Example: Building a Package Locally

1. Developed pynt
2. Wanted to install a new version
3. Use MELPA for that

# What was the error?

I had the following contents in `/Users/ebanner/melpa/recipes/pynt`.

```
(pynt :repo "ebanner/pynt" 
      :fetcher github
      :files ("pynt/*"))
```

Since I knew I wanted to build the package, I typed `SPC h d f package build`
and I stumbled upon `package-build-minor-mode`. So I enabled it.

The following message flashed across the screen.

```
Use C-c C-c to build this recipe.
```

I hit it and I got the following error:

```
package-build-current-recipe: Buffer is not visiting a recipe
```

This was unintuitive and I didn't understand. But then I decided to use `edebug`
to narrow down on the problem. I did `SPC h d f package-build-minor-mode` and
did clicked on the definition and then did `C-u M-<return> e f` which runs
`eval-defun`.

I then popped back over to the recipe buffer again and typed `C-c C-c`. This
time I was popped into `edebug` mode. I hit `s` many times. Until I got to the
following line.

```elisp
(unless (and (buffer-file-name)
             (file-equal-p (file-name-directory (buffer-file-name))
                           package-build-recipes-dir))
  (error "Buffer is not visiting a recipe"))
```
