Python mode is "fast enough" for most purposes, but is dog slow if you're doing your own rasterization or other tasks that involve nested loops. That's because the Jython virtual machine is simply way slower than native Java bytecode, and there's not much to be done about that. Jython was not designed to be used for speed.

If you'd like to use Python Mode, but find that some critical path in your sketch is too slow, you can implement parts of your code in "native" Java, and call your Java code from within your Processing sketch. Here's a quick example.

I did this on a Mac; linux will be very similar, and Windows... I don't know. You'll need a Java SDK, and you'll need to know where the processing `core.jar` file can be found, at least for this example.

```sh
$ mkdir native_demo
$ cd native_demo
$ mkdir -p com/example
$ cat >> com/example/Example.java
package com.example;

import processing.core.PApplet;

public class Example {
  private final PApplet p;

  public Example(final PApplet p) {
    this.p = p;
  }

  public void smear(long radius) {
    p.loadPixels();
    for (int y = 0, h = p.height; y < h; y++) {
      final double dy = Math.abs(y - h / 2);
      final int rowOffset = y * p.width;
      for (int x = 0, w = p.width; x < w; x++) {
        final double dx = Math.abs(x - w / 2);
        final double d = Math.sqrt(dx * dx + dy * dy);
        if (Math.random() * radius < d) {
          p.pixels[rowOffset + x] = 0xFFFFFFFF;
        } else {
          p.pixels[rowOffset + x] = 0x00000000;
        }
      }
    }
    p.updatePixels();
  }
}
^D
$ javac -source 1.7 -target 1.7 -cp ~/Processing.app/Contents/Java/core.jar com/example/Example.java
$ jar cvf /tmp/example.jar com/
```

Now, in Python Mode, do `Sketch > Add File...`, and select the jar file you created. Then here's the sketch that uses the Java code you wrote:

```python
from com.example import Example

def setup():
    size(500, 500)
    stroke(0xFFFF3355)
    strokeWeight(2)
    global e
    e = Example(this)

def draw():
    r = long(noise(millis() / 1000.0) * 300)
    # Do some drawing with the native Java routine...
    e.smear(r)
    # Then do some in Python.
    line(250, 250, 250 + r, 250)
```