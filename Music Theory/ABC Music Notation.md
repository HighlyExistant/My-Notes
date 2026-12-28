In music notation % denotes a comment.
# The Header
We use 
```
% We use this to represent the reference 
% number, which is the start of a tune
X: 1
% This is the title of our tune
T: My Title
% Indicates the rythm
R: reel
% Indicates the meter
M: 4/4
% Indicates the base length, e.g. every note 
% will be either this length or a multiple of it
L: 1/8
```
## Keys
``` abc
X: 1
T: Fancy Tune
R: reel
M: 4/4
L: 1/8
C c D d
```
The symbol `K: Cmaj` denotes the mode or the key of the sound. By default it is set to `Cmaj`, which stands for C major scale. To write a ==**clef**== we need to specify it as
```
K:clef=bass
```
``` abc
K:clef=bass
G, A, C,
```
or if you want ==**tenor**==:
```
K: tenor
```
``` abc
K:tenor
G, A, C,
```
## Voices
The voice, combines multiple staffs together.
```
%%score {T1 B1}  
V:T1 
V:B1 clef=bass
[V:T1] C c D d
[V:B1] C, c, D, d,
```
``` abc
%%score {T1 B1}  
V:T1 
V:B1 clef=bass
[V:T1] C c D d
[V:B1] C, c, D, d,
```
We use `%%score {T1 B1}` purely to add the brackets.
# References
1. [notabc.app](https://notabc.app/abc/basics/)
2. [abcnotation wiki](https://abcnotation.com/wiki/abc:standard:v2.1)
3. [abcwiki.org](https://abcwiki.org/)
