### GS Dump Runner - How to use (Qt project only)

The GS dump runner is designed to automatically run and compare a large number of GS dumps and output any differences found w/pictures. It's not perfect, but it saves a heck of a lot of time!

`pcsx2-gsrunner` does not build by default. You need to right click in the solution explorer in VS, and select Build.

To use:

Run the python script to generate a baseline:
```
python test_run_dumps.py -runner path\to\baseline\pcsx2-gsrunnerx64-avx2.exe -dumpdir path\to\dump\baseline -gsdir path\to\gs\dumps -renderer dx11
```
Note: Renderer options are 'auto', 'dx11', 'dx12', 'gl', 'vulkan' or 'sw'

Compile the build with the changes you want to test.

Run the python script again to generate a test set:
```
python test_run_dumps.py -runner path\to\modified\pcsx2-gsrunnerx64-avx2.exe -dumpdir path\to\dump\modified -gsdir path\to\gs\dumps -renderer dx11
```
Note: Renderer options are 'auto', 'dx11', 'dx12', 'gl', 'vulkan' or 'sw'

Now, you can compare them:
```
python test_check_dumps.py -baselinedir path\to\dump\baseline -testdir path\to\dump\modified changes.html
```

It will log any different frames to both the terminal, as well as the HTML file you specify. It ain't pretty, but it gets the job done.