Python mode is "fast enough" for most purposes, but is dog slow if you're doing your own rasterization or other tasks that involve nested loops. That's because the Jython virtual machine is simply way slower than native Java bytecode, and there's not much to be done about that. Jython was not designed to be used for speed.

