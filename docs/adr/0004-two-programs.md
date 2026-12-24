# Two programs: a TypeScript brain and a Python body

AIRI's connection library is TypeScript. The well-kept libraries for virtual controllers and text recognition are Python; the Node ones for controllers are abandoned. So the brain is TypeScript and the eyes and hands are one Python program, the body. They talk in JSON lines over standard input and output. The body never knows the rules, and the brain never touches the desktop. Stopping the body releases every button, which makes the stop key simple.
