This page will provide simple instructions for using the scripting interface to control the lights.

Hello World example
-------------------
This example script turns all lights red.

```python
for light in lights:
    lights[light].send_rgb(255, 0, 0)
```