After installing codebook you can start a jupyter server with the following command.

```
jupyter notebook \
  --NotebookApp.kernel_manager_class=codebook.ExternalIPythonKernelManager \
  --Session.key='b""'
```

The next time you do a kernel restart 