# 19 - Responsive Design (Har Device Par Perfect)

## Maqsad
SparkPlayer har mobile model aur tablet resolution
par perfect chale. Ye MVP ka hissa hai, baad ka
kaam nahi. Hasan ki khaas shart hai.

## Usool
- Size sirf dp mein, text sp mein. Raw pixel kabhi nahi,
  warna har screen density par size badal jayega
- System font scaling ka ehtram karo (sp is liye hai)
- Video aspect ratio hamesha barqarar. Letterbox
  (kaali patti) theek hai, crop ya stretch default
  mein kabhi nahi. User khud zoom kare to alag baat
- Touch target kam az kam 48dp

## Window Size Classes (breakpoints)
Screen ki chauraai (width) dekh kar layout badlo:
- Compact: width < 600dp (aam phone, portrait)
  Single-column layout. Neeche controls, upar video.
  Recent files ek list mein.
- Medium: 600dp - 839dp (bara phone landscape,
  chhota tablet, foldable khula hua)
  Zyada saans wali layout, controls phailay hue,
  list do column ho sakti hai.
- Expanded: width >= 840dp (tablet, bara foldable)
  Two-pane layout: ek taraf list/library,
  doosri taraf player. Dono ek saath nazar aayen.

Height bhi dekho: landscape phone mein height kam
hoti hai, controls chhote aur side par rakho taake
video ko zyada jagah mile.

## Safe Areas (notch / punch-hole)
- Controls aur subtitle overlay hamesha safe area
  ke andar. Notch, punch-hole camera aur rounded
  corners se koi button ya subtitle na takraye
- Portrait aur landscape dono mein check karo,
  landscape mein notch side par aa jata hai
- Window insets (system bars + display cutout)
  Compose mein sahi tareeqay se apply karo

## Rotation
- Ghumane par video wahi se chale, position,
  subtitle delay aur speed barqarar rahe
- Layout size class ke hisaab se khud badal jaye,
  app restart ya playback rukna qabool nahi
- Player state ViewModel mein rakho, Activity
  recreate honay par kuch na khoye

## Subtitle aur Controls
- Subtitle ka size screen ke hisaab se scale ho,
  tablet par phone jitna chhota na lage
- Subtitle hamesha video ke andar, safe area mein,
  controls aane par upar uth jaye, dhake nahi
- Gesture zones (brightness/volume swipe) har
  size par kinaron par hi rahen

## Performance (low-end lazmi)
- 2 GB RAM wale phone par smooth chalna shart hai
- Hardware decoding pehle, software fallback baad mein
- List mein thumbnails halke, scroll mein jank nahi
- Bara tablet ho ya chhota phone, frame drop nahi

## Testing Matrix (har release se pehle)
| Device size | Misal | Kya check karna hai |
|---|---|---|
| Chhota phone | 360x640dp | Controls fit, text kata nahi |
| Aam phone | 393x873dp | Portrait + landscape, notch |
| Bara phone | 412x915dp | Punch-hole safe area |
| Chhota tablet | 600x960dp | Medium layout |
| Tablet | 800x1280dp | Two-pane layout |
| Low-end | 2 GB RAM | Smooth playback, garam nahi |

Emulator par ye sizes ban jate hain, har asal
model lena zaroori nahi. Ek asal low-end phone
par test lazmi hai.

## Baad ke liye (v1 mein nahi)
- Foldable ki khaas postures (tabletop mode)
- Android TV layout aur remote navigation
- Chromebook window resizing ki bareek tuning
Ye sab baad mein, lekin size-class wali bunyad
v1 se hi hogi taake baad mein asani ho.
