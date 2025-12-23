---
name: jazz-piano
description: Jazz piano theory and performance reference. Use when discussing jazz voicings, chord progressions, scales, comping, or piano techniques. Helpful for ChordBoy MIDI controller development.
---

# Jazz Piano Skill

Expert-level jazz piano knowledge for theory, voicings, harmony, and performance techniques.

## When to Use This Skill

Invoke this skill when:
- Building or modifying chord voicings in ChordBoy
- Discussing jazz harmony, progressions, or voice leading
- Working on MIDI note generation for jazz chords
- Explaining jazz piano concepts to users
- Implementing new chord types or voicing algorithms

## Quick Reference

### Essential Voicing Types

| Voicing | Structure | Best For |
|---------|-----------|----------|
| Shell | Root + 3rd + 7th | Simple comping, solo piano |
| Rootless A | 3-5-7-9 | Ensemble (bass covers root) |
| Rootless B | 7-9-3-5 | Ensemble, smooth voice leading |
| Drop 2 | 2nd voice dropped octave | Block chord melodies |
| Quartal | Stacked 4ths | Modal jazz, sus chords |
| Upper Structure | Triad over tritone | Altered dominants |

### Core Progressions

- **ii-V-I Major**: Dm7 → G7 → Cmaj7
- **ii-V-i Minor**: Dm7b5 → G7alt → Cm7
- **Turnaround**: Cmaj7 → A7 → Dm7 → G7
- **Backdoor**: Fm7 → Bb7 → Cmaj7
- **Tritone Sub**: Dm7 → Db7 → Cmaj7

### Scale-Chord Relationships

| Chord Type | Scale Options |
|------------|---------------|
| maj7 | Ionian, Lydian |
| m7 | Dorian, Aeolian |
| 7 (dominant) | Mixolydian, Lydian Dominant |
| 7alt | Altered (melodic minor mode 7) |
| m7b5 | Locrian, Locrian #2 |
| dim7 | Whole-half diminished |

## Detailed References

For in-depth information, see:
- [voicings.md](voicings.md) - Complete voicing guide
- [progressions.md](progressions.md) - Chord progressions and reharmonization
- [scales.md](scales.md) - Scales, modes, and chord-scale theory
- [techniques.md](techniques.md) - Performance techniques and pianist styles

## ChordBoy Integration Notes

When implementing voicings in ChordBoy:

1. **Voice Leading**: Minimize motion between chords. The 7th of one chord should resolve to the 3rd of the next in ii-V-I.

2. **Register**: Keep rootless voicings around middle C (C3-C5). Too low = muddy, too high = thin.

3. **Chord Diffing**: Only change notes that need to change. Common tones should sustain.

4. **Root Handling**: When bass is present, omit roots from piano voicings. Solo piano needs roots.

5. **Extensions**: Build from the shell (3rd + 7th), then add 9ths, 11ths, 13ths as color.
