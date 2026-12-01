# Adding directions in a music document

A 'direction' is any instructions that encodes a performance indication, such as a dynamics or a mere textual directive. In general a direction is not specifically attached to a music event (note, chord or rest). And therefore the issue is how to specify the placement.

https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/direction/

We focus on dynamics in the following.

## Dynamics

In Music21, dynamics correspond to a class https://music21.org/music21docs/moduleReference/moduleDynamics.html#module-music21.dynamics. A dynamics object can be inserted in a stream at a specific position.

```python
from music21 import dynamics, note, stream

s = stream.Stream()
n1 = note.Note('C4', quarterLength=1)
n2 = note.Note('D4', quarterLength=1)
n3 = note.Note('E4', quarterLength=1)
s.append([n1, n2, n3])

cresc = dynamics.Crescendo([n1, n2, n3])
s.insert(0, cresc)
```

This is also, implicitly,  the way it works in MusicXML: we add a ``direction`` element in the music flow.

```xml
<direction placement="below">
   <direction-type>
      <dynamics default-y="-67">
         <f/>
      </dynamics>
   </direction-type>
   <sound dynamics="100"/>
</direction>
```

In MEI, see https://music-encoding.org/guidelines/v5/content/cmn.html#cmnDynam.

```xml
<dynam staff="1" tstamp="1">p</dynam>
```



