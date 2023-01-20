## Jupyter notebook

You can get a Jupyter notebook in a browser tab (accessible from anywhere on the internet) using Jupyter server on any Jetstream2 instance. It's best if you start the server from the root of the ofo-share folder so you have easy access to all files there. Run:

```
cd /ofo-share/
/ofo-share/utils/environments/jetstream/jupyter-notebook.sh
```

then copy the last URL shown in the terminal and paste it into a browser. Inside the notebook you should be able to choose different "kernels" (conda environments) that are configured for the user account running the server. It defaults to the environment that was activated at the time the notebook was started. When you're done, shut down the notebook server (either from the notebook or the terminal) to prevent access to the server by others.
