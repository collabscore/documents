# Directions and articulations: from Music21 to XML encodings

This document lists music notation elements that qualify the core music content (notes, chords, rests, grouped in voices). Since the denomination is highly variable,
we adopt a consistent (yet arbitrary) vocabulary, and refer to its correspondence in the programming and encoding tools. 

At the highest level we distinguish

 - **Directions**: any instruction that encodes a performance indication that is *not specifically attached to a music event* (note, chord or rest). Dynamics or textual instructions are examples of directions.
 - **Articulations**: a property attached to either a single event or a group of events. A *staccato* is an example of a single event articulation ; a *slur* is an example of a multi event articulation.

For each element, we give it expression in Music21 (and refer to the corresponding documentation). Then the transcription of the element in MusicXML and MEI is given.

## Directions

Since a direction is not attached to a specific event, we must specify where is has to be inserted in the notation layout. This is  done by an explicit 
position relative to the beginning of a measure, and some other optinal positioning attributes (.e.g, above or below the staff).
### Dynamics

In Music21, dynamics correspond to a class https://music21.org/music21docs/moduleReference/moduleDynamics.html#module-music21.dynamics. A dynamics object can be inserted in a stream at a specific position.

```python
s = stream.Stream()
s.insert(0, note.Note('E-4', type='half'))
s.insert(2, note.Note('F#5', type='half'))
s.insert(0, dynamics.Dynamic('pp'))
s.insert(1, dynamics.Dynamic('mf'))
s.insert(3, dynamics.Dynamic('fff'))
```

In MusicXML, dynamics belong to the general category of *directions* (see
https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/direction/). Example of a ``direction`` element in the music flow.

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
### Other directions : segno, metronome, footnote, octave-shift

Todo, not exhaustive.

## Single-event articulations

In Music21, SE articulations belong to the general category of *articulations* (https://music21.org/music21docs/usersGuide/usersGuide_32_articulations.html)..
This includes:
 - Accents
 - Fingering
 - Bow direction
 - ...

Note: the doc refers to a Chapter 23 devoted to "Expressions and ornaments" but it does seem to exist yet.

### Accents

```python
n2 = note.Note('d5')
n2.articulations = [articulations.StrongAccent()]
n2.quarterLength = 0.75
s.append(n2)
```

## Multi events articulations

In Music21, multi events articulations belong to the general category of *spanners* (https://music21.org/music21docs/usersGuide/usersGuide_29_spanners.html). 
This includes
 - Slurs
 - Crescendi / descr.
 - Glissandi
 - Octaviattions

In general, one collects the events covered by the ME articulation, and give the list as parameter to the articulation object.

### Slurs

```python
m2 = p.getElementsByClass('Measure')[1]
f = m1.notes[-1]
g = m2.notes[0]
a = m2.notes[1]
sl2 = spanner.Slur([f, g, a])
```

### Crescendi / decrescendi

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



