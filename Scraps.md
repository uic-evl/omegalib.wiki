This page contains random notes of current work.

### Random things
Blah

Method(s)| Description
|---|---|
**static** `Stat create(string name, StatType type)` | creates a new statistic counter
**static** `Stat find(string name)` | Finds an existing statistic counter. For example, do `fps = Stat.find('fps')` to get the system FPS counter
`float getCur()`, `float getMin()`, `float getMax()`, `float getAvg()` |
`startTiming()`, `stopTiming()` |
`addSample(float sample)` |

```
This is an example containing some code.
if(a):
    b = c + d
    print(b)
```

In C++ this would be:
```
void main()
{
    int b = c + d;
    printf("%s", b);
}
```

### `StatType` 
The `StatType` enumeration lists the possible stat types supported by omegalib:
- `StatType.Time`
- `StatType.Memory`
- `StatType.Primitive`

