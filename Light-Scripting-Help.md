This page will provide simple instructions for using the scripting interface to control the lights.

Hello World example
-------------------
This example script turns on the red, green, and blue channels of each light sequentially.

```python
for light in lights:
    print("Testing light", light)
    print("Red")
    lights[light].send_rgb(255, 0, 0)
    sleep(1)
    print("Green")
    lights[light].send_rgb(0, 255, 0)
    sleep(1)
    print("Blue")
    lights[light].send_rgb(0, 0, 255)
    sleep(1)
    lights[light].send_rgb(0, 0, 0)
```