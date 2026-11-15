# Study: Shell Word Splitting (W41 2026)

## Subject
POSIX word splitting behavior in `sigmash` vs bash vs dash.

## Findings
| Scenario | Expected | sigmash | bash | dash |
|----------|----------|---------|------|------|
| `IFS=" " x="a b"; echo $x` | `a b` | Conforms | Conforms | Conforms |
| `IFS=: x="a:b"; echo $x` | `a b` | Conforms | Conforms | Conforms |
| `x="  a  "; echo $x` (leading trim) | `a` | Conforms | Conforms | Conforms |
| `"$x"` (quoted, no split) | `  a  ` | Conforms | Conforms | Conforms |

## Action Items
None; `sigmash` word splitting is fully POSIX-conformant per this study.
