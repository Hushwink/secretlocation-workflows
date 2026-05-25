# Per-Dino Prompt Appendix
> Verbatim five-beat JSON prompts extracted from the "dino animation engine" sheet. Copy the relevant block as your ComfyUI starting prompt. See DINO-ANIMATION-WORKFLOW.md for the pipeline.

## Stegosaurus

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore gait, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame as if the camera is tracking perfectly",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "short step length, slow cadence, heavy weight transfer",
      "massive body weight with minimal vertical bounce",
      "plates remain rigid with only subtle inertial settling",
      "tail held level as counterbalance, thagomizer stable"
    ],
    "beats": {
      "beat_1": "Stegosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Torso is centered in frame. Front left and rear right feet are firmly planted beneath the body; front right and rear left are slightly back, all contacting the ground. Body mass centered low between limbs. Head forward, neck relaxed. Plates steady. Tail level as counterbalance. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight shifts subtly onto the planted front left and rear right feet with a heavy, slow transfer. Rear left foot lifts slowly with minimal flexion and steps forward a short distance. While this happens, the planted feet slide gently backward under the torso like a treadmill belt (controlled, continuous), keeping the torso centered and preventing forward/back rocking. Skin compresses slightly under weight. Minimal vertical bob. Plates remain rigid.",
      "beat_3": "Rear left foot plants ahead of its previous position. Front right foot now lifts and steps forward in a controlled, short stride. The other planted feet continue a subtle backward treadmill slide under the body. The torso remains centered in frame; motion reads as forward walking without the dinosaur actually traveling. Head and neck show only slight inertial sway. Tail makes a small stabilizing adjustment.",
      "beat_4": "Weight transfers onto the newly planted rear left and front right feet. Rear right foot lifts and steps forward minimally. The remaining planted feet continue the gentle backward treadmill slide. The stegosaurus stays heavy and grounded--no bouncy gait, no abrupt acceleration. Plates settle subtly with inertia, not flapping or wobbling.",
      "beat_5": "Rear right foot plants forward, completing the slow diagonal rhythm. Front left foot begins to lift and step forward slightly to re-establish the original stagger. Throughout, the torso stays centered as if camera-following, and the planted feet maintain a controlled backward slide to preserve the treadmill illusion. Tail and head return toward their original orientation.",
      "beat_return": "Return seamlessly--pixel for pixel--to the precise pose from Beat 1: same torso position centered in frame, same foot placements and stagger, same body weight distribution, same head angle, tail orientation, plate alignment, lighting, and silhouette, forming a continuous loop."
    }
  }
}
```

### Walk Alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore gait, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame as if the camera is tracking perfectly",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "short step length, slow cadence, heavy weight transfer",
      "massive body weight with minimal vertical bounce",
      "plates remain rigid with only subtle inertial settling",
      "tail held level as counterbalance, thagomizer stable"
    ],
    "beats": {
      "beat_1": "Stegosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Torso is centered in frame. Front left and rear right feet are firmly planted beneath the body; front right and rear left are slightly back, all contacting the ground. Body mass centered low between limbs. Head forward, neck relaxed. Plates steady. Tail level as counterbalance. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight shifts subtly onto the planted front left and rear right feet with a heavy, slow transfer. Rear left foot lifts slowly with minimal flexion and steps forward a short distance. While this happens, the planted feet slide gently backward under the torso like a treadmill belt (controlled, continuous), keeping the torso centered and preventing forward/back rocking. Skin compresses slightly under weight. Minimal vertical bob. Plates remain rigid.",
      "beat_3": "Rear left foot plants ahead of its previous position. Front right foot now lifts and steps forward in a controlled, short stride. The other planted feet continue a subtle backward treadmill slide under the body. The torso remains centered in frame; motion reads as forward walking without the dinosaur actually traveling. Head and neck show only slight inertial sway. Tail makes a small stabilizing adjustment.",
      "beat_4": "Weight transfers onto the newly planted rear left and front right feet. Rear right foot lifts and steps forward minimally. The remaining planted feet continue the gentle backward treadmill slide. The stegosaurus stays heavy and grounded--no bouncy gait, no abrupt acceleration. Plates settle subtly with inertia, not flapping or wobbling.",
      "beat_5": "Rear right foot plants forward, completing the slow diagonal rhythm. Front left foot begins to lift and step forward slightly to re-establish the original stagger. Throughout, the torso stays centered as if camera-following, and the planted feet maintain a controlled backward slide to preserve the treadmill illusion. Tail and head return toward their original orientation.",
      "beat_return": "Return seamlessly--pixel for pixel--to the precise pose from Beat 1: same torso position centered in frame, same foot placements and stagger, same body weight distribution, same head angle, tail orientation, plate alignment, lighting, and silhouette, forming a continuous loop."
    }
  }
}
```

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and continuous",
      "massive body weight with deliberate vertical movement on breathing",
      "plates remain rigid",
      "tail held level with continuous slow drift",
      "no exaggerated motion or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Stegosaurus in neutral IDLE stance on green screen. Torso centered. All four feet planted wide. Body mass sits low between the limbs. Head forward, neck in relaxed S-curve. Plates aligned along the dorsal ridge. Tail level, thagomizer hanging steady. Breathing visible in the flanks.",
      "beat_2": "A deep breathing cycle begins. The ribcage visibly expands outward and upward, stretching the skin across the flanks. The torso lifts noticeably as the lungs fill. A clear lateral weight bias develops toward the left forelimb – the shoulder dips and the opposite flank rises. The neck begins a slow deliberate drift to the right, independent of the torso shift. Tail starts a lazy leftward arc.",
      "beat_3": "Breathing reaches full peak expansion – the flanks are visibly distended. A distinct blink occurs, eyelids closing and reopening with weight. The head makes a clear stabilizing correction, tilting slightly downward as the neck reaches its rightward extent. The tail continues its leftward drift, now visibly out of phase with the torso motion, creating overlapping movement across the entire body.",
      "beat_4": "Exhale begins. The ribcage contracts and the torso settles downward with visible weight. The lateral bias slowly reverses – weight transfers back through center toward the right side. The neck begins easing back leftward, lagging behind the torso shift by a full beat. Tail reverses direction, starting a slow rightward drift with heavy delayed inertia. Plates catch light differently as the dorsal line shifts.",
      "beat_5": "Exhale completes. The head makes a deliberate corrective tilt, readjusting from the neck drift. Weight distribution evens out across all four limbs with visible settling in the shoulders. The tail completes its rightward counter-drift and begins to decelerate. A second smaller breath cycle is just beginning, keeping the flanks in constant motion.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Weight centered, neck forward, tail level, breathing rhythm continuous."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and continuous",
      "massive body weight with deliberate movement",
      "plates remain rigid",
      "tail held level with continuous independent drift",
      "no exaggerated motion or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Stegosaurus in neutral IDLE stance on green screen. Torso centered. All four feet planted. Body mass low between limbs. Head forward, neck relaxed. Plates steady along the spine. Tail level as counterbalance.",
      "beat_2": "A lateral weight bias develops across the torso, shifting noticeably toward the right shoulder. The right forelimb compresses visibly under the load while the left flank rises. The neck begins a very slow lateral drift to the left — opposite the weight shift — creating a clear counterbalance arc. Breathing expands the flanks with visible rib motion. Tail starts a slow independent rightward drift.",
      "beat_3": "The weight bias reaches its peak rightward extent. A soft blink occurs during the hold. The head dips slightly as the neck reaches full leftward extension, pulled by gravity at the end of its arc. The tail continues its slow independent drift out of phase with the torso — it is now moving rightward while the torso weight begins to reverse. Flanks contract on the exhale.",
      "beat_4": "Weight transfers back through center and continues leftward. The left shoulder now compresses as it receives the load. The neck reverses, beginning a slow drift back toward the right, lagging behind the torso shift. The tail slows its rightward motion and begins reversing with heavy inertia. A new inhale expands the flanks visibly. Every part of the body is in continuous overlapping motion.",
      "beat_5": "The leftward weight bias peaks and begins settling back toward center. The neck completes its rightward return, the head making a deliberate corrective nod. The tail decelerates its leftward return drift. Weight redistributes evenly across all four planted limbs with visible settling. Breathing continues — flanks never stop moving.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore gait, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame as if the camera is tracking perfectly",
      "transition from walk-in-place into idle stance",
      "no abrupt stopping or snapping",
      "feet transition from treadmill sliding to fully planted gradually",
      "short step length fades into placement rather than distinct stepping",
      "massive body weight with minimal vertical bounce",
      "plates remain rigid with only subtle inertial settling",
      "tail held level as counterbalance with minimal movement",
      "no exaggerated motion or visible loop seams"
    ],
    "beats": {
      "beat_1": "Stegosaurus is in a steady walk-in-place cycle. One diagonal pair of feet is planted, the others mid-transition. The torso remains centered and low. Motion is slow, heavy, and continuous. Head and neck exhibit slight inertial sway. Tail provides subtle stabilization.",
      "beat_2": "Deceleration begins. Step length shortens slightly and movement becomes more controlled. The next hind foot lifts with even less height than before and places forward in a shorter, more deliberate motion. Planted feet slide less than earlier in the cycle. The torso dips slightly under weight transfer. Plates remain rigid.",
      "beat_3": "Reduced motion phase. The next step becomes more of a placement than a step. The foot settles gently under the body rather than reaching forward. Sliding continues but is diminishing. The torso compresses slightly more into the limbs during weight transfer. Head sway reduces in amplitude. Tail continues a minimal delayed stabilization.",
      "beat_4": "Final placement phase. Limbs settle into a stable four-point stance. There is no distinct stomp or final impact—movement fades into full weight distribution. Sliding motion stops completely. The body sinks subtly into the limbs as weight equalizes. Plates remain fully stable. Tail continues a very slight inertial drift before stabilizing.",
      "beat_5": "Settling + breathing takeover. The torso stabilizes and transitions into a slow breathing rhythm. The ribcage expands subtly and lifts the body slightly. The head makes a very small correction toward neutral. The tail eases into a stable alignment. All motion becomes minimal and continuous.",
      "beat_return": "Return seamlessly—pixel for pixel—to the exact pose of the idle loop starting frame: identical torso position, foot placement, weight distribution, head angle, tail orientation, plate alignment, lighting, and silhouette."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore gait, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame as if the camera is tracking perfectly",
      "transition from idle stance into walk-in-place motion",
      "no abrupt initiation, snapping, or visible push-off",
      "all four feet begin fully planted",
      "feet transition from full support to low, placement-driven stepping with gradual treadmill slide",
      "short step length with slow cadence emerging gradually",
      "massive body weight with minimal vertical bounce",
      "plates remain rigid with only subtle inertial settling",
      "tail held level as counterbalance with minimal delayed movement"
    ],
    "beats": {
      "beat_1": "Stegosaurus is in a neutral idle stance. All four feet firmly planted. Torso centered and low between the limbs. Head forward, neck relaxed. Plates aligned and steady. Tail level. Slow breathing visible. This matches the idle loop exactly.",
      "beat_2": "Intent phase begins subtly. Breathing tightens slightly and a faint forward weight bias develops. The torso leans almost imperceptibly. Pressure increases slightly in a diagonal pair of limbs. No stepping yet. The tail lags slightly behind this shift with minimal inertia. Plates remain completely rigid.",
      "beat_3": "Commitment phase. Weight transfers more clearly across the support limbs. One limb begins to unload but shows almost no visible lift yet. The torso compresses slightly downward under shifting load. The first hint of treadmill motion appears in the planted feet, extremely subtle. Head makes a tiny stabilization adjustment.",
      "beat_4": "First step emerges. The unloading limb lifts minimally and moves forward in a short, low arc. The planted feet begin a gentle backward slide, establishing the treadmill illusion. The body does not lurch—mass redistributes smoothly through the torso. The head dips slightly with the new load path. Tail provides a small delayed stabilization.",
      "beat_5": "First planted step accepts weight. The foot settles softly but heavily into position. The torso rises slightly from compression. A second limb begins preparing to move, establishing the diagonal walking rhythm. Sliding motion becomes more consistent. Head and tail ease into their subtle walk-phase behavior.",
      "beat_return": "Seamlessly enter the first full phase of the Stegosaurus walk loop: identical torso position, foot timing, weight distribution, head angle, tail orientation, plate alignment, lighting, and silhouette."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy herbivore with thagomizer defense, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and physically grounded",
      "massive body weight with deliberate shifting",
      "plates remain rigid",
      "thagomizer tail is the primary weapon — it shifts into ready position but does not swing",
      "no exaggerated motion or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Stegosaurus in neutral IDLE stance on green screen. Torso centered. All four feet planted. Body mass sits low between the limbs. Head forward, neck relaxed. Plates aligned. Tail level with thagomizer hanging naturally. Breathing visible in the flanks.",
      "beat_2": "Defensive awareness triggers. The head turns noticeably toward an off-camera stimulus — a clear lateral rotation driven from the base of the neck. Simultaneously, weight begins a visible rearward transfer, loading the hindlimbs more heavily. The front shoulders visibly lighten and rise slightly. The tail begins lifting and drifting toward the opposite side of the stimulus, bringing the thagomizer into a ready arc. Breathing quickens visibly.",
      "beat_3": "Full defensive posture. The hindlimbs are now clearly loaded — the haunches compress under the shifted weight. The head holds its oriented position toward the threat with the neck taut and extended. The tail has risen to a deliberate ready angle, thagomizer elevated and shifted to the side, prepared for a lateral sweep. The dorsal plates catch light at a new angle as the spine adjusts to the rearward weight bias. A clear blink occurs.",
      "beat_4": "Holding and assessing. The head makes a distinct corrective turn, refining its lock on the stimulus. The body holds its rear-loaded defensive crouch. The tail performs a slow, weighted adjustment — the thagomizer repositions with heavy inertia, settling into its ready alignment. Breathing is deep and visible, flanks expanding and contracting with each cycle. Weight remains biased rearward.",
      "beat_5": "Threat diminishes. The head begins easing forward from its locked orientation. Weight starts transferring forward again — the front shoulders visibly compress as they receive load. The tail slowly descends from its raised ready position, the thagomizer lowering with deliberate gravity. Breathing deepens and slows. The body begins its return to a neutral distribution.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward, weight centered, tail level, thagomizer at rest, breathing steady."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart stegosaurus, accurate Late Jurassic anatomy, grounded quadrupedal biomechanics, heavy slow-moving herbivore, realistic skin texture and plate keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and continuous",
      "massive body weight with deliberate movement",
      "plates remain rigid",
      "curiosity expressed through neck extension and head orientation",
      "no exaggerated motion or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Stegosaurus in neutral IDLE stance on green screen. Torso centered. All four feet planted. Body mass low. Head forward, neck relaxed. Plates steady. Tail level. Breathing visible.",
      "beat_2": "Curiosity initiates. The head lifts noticeably and begins a clear lateral turn toward an off-camera stimulus. The neck extends forward and to the side, visibly lengthening from its resting S-curve. Weight shifts forward onto the forelimbs — the front shoulders compress as they take more load. The tail drifts in the opposite direction as a natural counterbalance. Breathing continues with visible flank motion.",
      "beat_3": "Full investigation posture. The neck is now clearly extended toward the stimulus, head oriented and slightly tilted as if examining something at ground level. A distinct slow blink occurs. The forelimbs are visibly loaded — the shoulders are lower and more compressed than in idle. The tail has drifted to its full counterbalance position opposite the head extension. The entire body reads as leaning into curiosity without any feet leaving the ground.",
      "beat_4": "Sustained interest. The head performs a deliberate secondary tilt — the opposite direction from beat 3 — as if viewing the stimulus from a new angle. The neck holds its extended position. The body sways very slightly as the head repositions, creating a visible ripple of weight redistribution through the torso. The tail adjusts with delayed response. Breathing continues, flanks expanding visibly.",
      "beat_5": "Interest fades. The head begins withdrawing, the neck retracting back toward its resting curve. Weight transfers rearward off the forelimbs — the front shoulders rise visibly as they unload. The tail begins drifting back toward center. The head tilt neutralizes. A final slow blink occurs as the animal settles. Breathing deepens.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward, neck at rest, weight centered, tail level."
    }
  }
}
```

### Workflow files
- **Main workflow:** `FFLF_Loop_Cycle_81fr.json`
- **UPRES workflow:** `DinoUpscaler.json`
- **Interpolate workflow:** `interpolator.json`
- **Tracking template:** `stegamation.aep`

## T-Rex

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, extremely powerful large theropod biomechanics, massive hindlimbs, deep torso, heavy skull, thick muscular tail, realistic skin texture with subtle scaling and skin compression",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain perfectly centered in frame as if tracked precisely",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "moderate step length with slow, deliberate cadence",
      "clear alternating bipedal gait (left / right support phases)",
      "strong vertical motion driven by leg compression and push-off",
      "extreme body mass with visible weight transfer",
      "tail acts as primary heavy counterbalance with delayed inertia",
      "head stabilized with minimal bob, neck absorbing motion",
      "no running, no light or agile movement"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Hips centered in frame. Left foot planted under the center of mass supporting most of the weight. Right foot slightly behind preparing to step. Torso angled slightly forward from the hips. Tail extends straight back, heavy and level, acting as a counterbalance. Head forward, stable, slightly lowered due to skull weight. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight settles heavily onto the planted left foot. The body compresses downward noticeably as the limb absorbs the mass. Right foot lifts slowly and swings forward in a controlled, heavy arc. The planted foot slides subtly backward beneath the body. Tail shifts opposite the swinging leg with delayed, heavy inertia. Head remains relatively stable with slight downward dampening through the neck.",
      "beat_3": "Right foot plants forward with a firm, weight-bearing contact. Weight begins transferring onto it. The body rises slightly from the compression phase. Left foot begins to unload. The treadmill illusion continues with subtle backward sliding of planted feet. Tail reverses direction gradually with a slow, heavy follow-through. Hips remain perfectly centered.",
      "beat_4": "Weight transfers fully onto the right foot. The body compresses again under mass. Left foot lifts and swings forward in a slower, heavier arc than smaller theropods. Tail counterbalances strongly, moving opposite the stepping leg with noticeable inertia. Vertical motion is present but controlled – no bounce, only weight-driven compression and rise.",
      "beat_5": "Left foot plants forward with a solid, grounded contact. Weight begins shifting onto it. The right foot prepares to lift again. The planted foot continues subtle backward sliding to preserve the treadmill illusion. Head and neck stabilize quickly after minor motion. Tail settles toward neutral alignment with delayed inertia.",
      "beat_return": "Return seamlessly – pixel for pixel – to the exact pose from Beat 1: identical hip position centered in frame, identical foot placement and stride phase, same body angle, tail alignment, head orientation, lighting, and silhouette, forming a perfectly continuous loop."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull with binocular vision, vestigial forelimbs, thick muscular tail, realistic skin with scaling and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "tail acts as heavy counterbalance with delayed inertia",
      "vestigial forelimbs shift with torso motion",
      "head motion is controlled and deliberate",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus stands in neutral idle. One foot planted under center of mass, the other slightly back. Hips centered. Body angled forward from the hips. Tail extends straight back, heavy and level. Head forward, lowered by skull weight. Vestigial forelimbs hang naturally. Slow breathing visible in the deep torso.",
      "beat_2": "A deep inhale begins. The massive ribcage expands visibly, pushing the torso outward and slightly upward. The heavy skull dips forward as the chest rises — a clear countermotion. Weight shifts noticeably onto the forward-planted foot, compressing the leg visibly. The tail begins a slow lateral drift to the right, responding to the forward weight shift. Forelimbs sway slightly with the torso expansion.",
      "beat_3": "Peak breath hold. The torso is visibly expanded at its fullest. The head performs a slow deliberate lateral turn to the left — a clear rotation driven from the thick neck base. The skull weight pulls the motion through with momentum. A distinct blink occurs. The tail continues its rightward drift, now clearly out of phase with the head turn, creating overlapping motion. The rear foot compresses as weight redistributes.",
      "beat_4": "Exhale begins. The ribcage contracts visibly, the torso settling downward with heavy mass. The head reverses its turn, beginning a slow drift back toward center. Weight transfers rearward — the forward leg visibly extends as it unloads while the rear leg takes more compression. The tail reverses direction with heavy delayed inertia, beginning a leftward return. Forelimbs settle closer to the body.",
      "beat_5": "Exhale completes. The head finishes its return to forward-facing with a deliberate corrective nod. Weight evens out between both legs with visible settling. The tail decelerates its leftward drift. A new shallow breath begins — the flanks never fully stop moving. The body stabilizes into its resting configuration.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward, hips centered, tail level, breathing continuous."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull with binocular vision, vestigial forelimbs, thick muscular tail, realistic skin with scaling and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "tail acts as heavy counterbalance with delayed inertia",
      "head-driven idle with jaw and neck engagement",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus stands in neutral idle. One foot under center of mass, the other back. Hips centered. Torso angled forward. Tail heavy and level behind. Head forward, lowered by skull weight. Breathing visible.",
      "beat_2": "A weight shift develops through the hips. The torso rocks noticeably to the right, loading the right leg more heavily — visible compression in the thigh. The massive head begins a slow downward drift as if scanning the ground, the heavy skull pulling the neck into a visible arc. The tail responds with a clear leftward drift, counterbalancing the head drop. Breathing continues with visible torso expansion.",
      "beat_3": "The head reaches its lowest point in the downward scan. The jaw parts slightly — a visible gap appears between the upper and lower jaw, showing the tooth line. The neck is clearly extended in its downward arc. Weight holds on the right leg. The tail has drifted to its full leftward extent. A slow heavy blink occurs. The deep torso contracts on an exhale, visibly compressing.",
      "beat_4": "The head begins rising back up, the heavy skull creating visible effort in the neck muscles. The jaw closes slowly. Weight begins transferring leftward through the hips — the left leg starts compressing as it receives load. The tail reverses, beginning a slow rightward drift with heavy inertia lagging well behind the hip shift. A new inhale expands the ribcage visibly.",
      "beat_5": "The head completes its rise to forward-neutral with a deliberate settling nod. Weight evens out between both legs — visible redistribution in the thigh compression. The tail decelerates its rightward return. Breathing cycle continues with clear flank motion. The forelimbs have drifted slightly with the weight shifts and now settle to their resting hang.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull, thick muscular tail, realistic skin with subtle scaling and compression",
    "constraints": [
      "green screen background",
      "camera locked off",
      "hips remain perfectly centered in frame",
      "transition from walk-in-place into idle stance",
      "motion must show controlled deceleration, not abrupt stopping",
      "no sudden halts or snapping",
      "tail acts as heavy counterbalance with delayed inertia",
      "head remains stabilized with minimal movement",
      "feet transition from sliding (walk) to fully planted (idle)",
      "no forward translation, treadmill illusion fades out gradually"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus is in a steady walk-in-place cycle. One foot planted, the other mid-swing. Hips centered. Tail actively counterbalancing. Motion is rhythmic and established.",
      "beat_2": "Deceleration begins. Step length shortens slightly. The swing leg travels a reduced arc. The planted foot slides less than before. The overall cadence slows. Tail movement amplitude reduces slightly but retains delayed inertia.",
      "beat_3": "Reduced motion phase. The next step is shorter and more controlled. The body shows slightly increased compression during foot plant. Sliding continues but is noticeably diminishing. Head remains stabilized.",
      "beat_4": "Final step. One foot plants firmly under the center of mass. This step is decisive and slightly heavier. The opposite foot adjusts into a stable stance rather than completing a full stride. Sliding motion stops completely at the end of this beat. Tail continues moving briefly due to inertia.",
      "beat_5": "Settling + breathing takeover combined. The body compresses downward into the planted stance, then stabilizes. A subtle weight redistribution occurs between both legs. Tail finishes its delayed motion and eases into neutral alignment. Slow breathing begins — ribcage expands slightly and the body rises subtly into the idle posture.",
      "beat_return": "Match seamlessly into the first frame of the Tyrannosaurus idle loop: identical hip position, stance, body angle, tail alignment, head orientation, lighting, and silhouette."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull, thick muscular tail, realistic skin with subtle scaling and compression",
    "constraints": [
      "green screen background",
      "camera locked off",
      "hips remain perfectly centered in frame",
      "transition from idle stance into walk-in-place motion",
      "motion begins with intent and gradual commitment",
      "no abrupt acceleration or snapping",
      "tail acts as heavy counterbalance with delayed inertia",
      "head remains stabilized with minimal bob",
      "feet transition from planted to stepping with gradual treadmill slide",
      "no forward translation, treadmill illusion ramps in smoothly"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus is in a neutral idle stance. One foot planted under the center of mass, the other slightly back. Hips centered. Tail extended straight back. Head forward and stable. Slow breathing visible. This matches the idle loop exactly.",
      "beat_2": "Intent phase begins. Breathing tightens slightly. The torso leans subtly forward from the hips. Weight begins to bias toward the support leg. The head remains locked forward. The tail lags slightly behind this forward shift with delayed inertia. No stepping yet.",
      "beat_3": "Commitment phase. Weight transfers more fully onto the planted leg. The body compresses slightly downward as mass settles. The opposite leg begins to unload and prepare to lift. The treadmill slide is not yet active. This is a clear pre-movement commitment.",
      "beat_4": "First step begins. The unloaded leg lifts in a controlled arc and moves forward. The planted foot begins a subtle backward slide, introducing the treadmill illusion. Tail counterbalances strongly with delayed, heavy motion. Head remains stabilized.",
      "beat_5": "First step plants firmly. Weight transfers onto the new foot. The body rises slightly from compression. The second step begins forming with a steady, deliberate cadence. Sliding motion becomes consistent as the walk cycle is established.",
      "beat_return": "Seamlessly enter the first full phase of the Tyrannosaurus walk loop: identical hip position, stride phase, foot timing, tail alignment, head orientation, lighting, and motion rhythm."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull with binocular vision, vestigial forelimbs, thick muscular tail, realistic skin with scaling and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "tail acts as heavy counterbalance with delayed inertia",
      "vestigial forelimbs tuck closer during alertness",
      "head motion is controlled and deliberate, not snappy",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus stands in neutral idle. One foot under center of mass, the other slightly back. Hips centered. Body angled forward. Tail extends straight back, heavy and level. Head forward, lowered by skull weight. Vestigial forelimbs hang naturally. Slow breathing visible.",
      "beat_2": "Territorial awareness triggers. The head begins a clear, controlled lift — the heavy skull rising visibly as the neck muscles engage, creating visible tension along the neck. Simultaneously, the head rotates laterally toward an off-camera stimulus. Weight shifts noticeably rearward, loading the hindlimbs — the rear leg compresses visibly. The forelimbs draw distinctly closer to the chest. Breathing tightens and becomes shallower but remains visible. Tail holds level with a slow inertial lag developing.",
      "beat_3": "Full alertness. The head completes its turn and locks with binocular focus on the stimulus — the skull is now clearly oriented off-axis from the body. The jaw parts visibly, revealing the tooth line in a clear display of readiness. The torso has risen noticeably as the animal loads its hindlimbs into a power stance. The rear leg shows deep compression under the shifted weight. The tail begins a deliberate lateral counterbalance sweep, moving opposite to the head orientation with heavy momentum.",
      "beat_4": "Holding under tension. The head makes a distinct corrective adjustment — a visible re-orientation tightening its lock on the stimulus. The jaw slowly closes back toward neutral but does not fully shut, maintaining a visible gap. The neck remains elevated and taut. Breathing is controlled but each cycle is clearly visible in the deep torso. The tail completes its counterbalance sweep and holds with a final weighted settling motion. Forelimbs stay tucked tight.",
      "beat_5": "Assessment phase. A single slow blink occurs — eyelids close and reopen with deliberate weight. The torso begins settling back from its raised alert posture, visibly lowering. The head eases down but retains its oriented position ”‛ still watching, but with reduced tension. Weight begins redistributing forward from the hindlimbs. The tail eases toward neutral alignment. Breathing deepens noticeably.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head returns to forward-lowered angle, neck relaxes, hindlimb compression redistributes, forelimbs return to natural hang, tail lowers to level alignment."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart Tyrannosaurus rex, accurate Late Cretaceous anatomy, massive apex theropod, powerful hindlimbs, deep torso, heavy skull with binocular vision, vestigial forelimbs, thick muscular tail, realistic skin with scaling and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "tail acts as heavy counterbalance with delayed inertia",
      "head motion is investigative, not aggressive",
      "no sudden lunging or jaw snapping",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Tyrannosaurus stands in neutral idle. One foot under center of mass, the other slightly back. Hips centered. Body angled forward. Tail heavy and level. Head forward, lowered by skull weight. Slow breathing visible.",
      "beat_2": "Predatory interest initiates. The head lifts noticeably and tilts to one side — a clear lateral cock that engages binocular vision toward an off-camera stimulus. The nostrils flare visibly as the animal scents the air. The motion is slow and investigative. The body leans forward from the hips with a visible torso angle change. The forward leg compresses clearly under the increased forward weight. Tail begins a slow drift in the opposite direction, counterbalancing the forward lean.",
      "beat_3": "Deep investigation. The neck extends forward visibly, the head reaching out to increase proximity without stepping. The tilt partially resolves as both eyes orient on the stimulus. The forward lean increases — the torso angle is now clearly different from idle, the animal is visibly leaning into its curiosity. Weight is heavily biased onto the forward foot with clear leg compression. Nostrils remain flared. The tail has drifted to a full counterbalance position. Breathing continues with visible rib motion.",
      "beat_4": "Engaged assessment. The head performs a distinct secondary tilt — the opposite direction from beat 2 — triangulating the stimulus from a new angle. The tilt is clear and deliberate. The neck holds its extended reach. Breathing is steady but visibly elevated. The body holds its forward lean. A slow blink occurs. The tail continues its delayed counterbalance drift, moving through a slow correction arc with heavy inertia.",
      "beat_5": "Interest fades. The head draws back from its extended position, the neck visibly retracting. The tilt neutralizes with a clear corrective motion. Nostrils relax. The torso settles back toward its idle angle — visible rearward weight transfer as the forward leg extends and the rear leg takes load. The tail eases toward its neutral alignment with heavy deceleration. Breathing returns to idle depth and rhythm.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward-lowered, neck at baseline, torso angle at idle, weight distributed, tail level."
    }
  }
}
```

### Workflow files
(none in sheet)

## Dandakosaurus

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate early theropod anatomy based on known fossil evidence, medium-sized bipedal predator, balanced mass distribution, agile but grounded locomotion, realistic skin texture with fine scales and subtle surface variation",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame as if perfectly tracked",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "moderate step length with slightly quicker cadence than large theropods",
      "controlled vertical motion with lighter compression than massive species",
      "clear alternating bipedal gait (left leg / right leg support phases)",
      "tail acts as dynamic counterbalance with slightly more responsiveness than in heavy theropods",
      "head stabilized but slightly more reactive due to lighter build",
      "no exaggerated bounce or running behavior"
    ],
    "beats": {
      "beat_1": "Dandakosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Hips centered in frame. Left foot planted under the body, right foot slightly back preparing to step. Torso angled slightly forward. Tail extended straight back as a counterbalance. Head forward with slight alert posture. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight shifts onto the planted left foot with moderate compression. The body lowers slightly but remains controlled and efficient. Right foot lifts and swings forward in a clean arc with more agility than a heavy theropod. The planted foot slides subtly backward beneath the body. Tail shifts opposite the swinging leg with smooth responsiveness. Head follows with slight inertial movement.",
      "beat_3": "Right foot plants forward. Weight transfers smoothly onto it with less delay than in heavier species. The body rises slightly. Left foot begins to unload. The treadmill illusion continues with subtle backward sliding. Tail reverses direction fluidly. The head stabilizes quickly after minor motion.",
      "beat_4": "Weight settles onto the right foot. The body compresses slightly again. Left foot lifts and swings forward with a controlled but more agile stride than large theropods. Tail counterbalances with a slightly quicker response. Vertical motion remains subtle and efficient.",
      "beat_5": "Left foot plants forward. Weight begins shifting onto it. The right foot prepares to lift. The cycle maintains a steady rhythm with minimal wasted motion. Tail and head return toward neutral alignment.",
      "beat_return": "Return seamlessly – pixel for pixel – to the exact pose from Beat 1: identical hip position, foot placement, stride phase, posture, tail alignment, head orientation, lighting, and silhouette, forming a perfect loop."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate Early Jurassic anatomy, medium-sized bipedal theropod, agile predator build, long balancing tail, bird-like alertness, realistic skin with fine scaling",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is visible, continuous, and lighter than megafauna",
      "tail acts as dynamic counterbalance with quicker response than larger theropods",
      "head motion is alert and bird-like in quality",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Dandakosaurus stands in neutral idle. Both feet planted, weight balanced. Hips centered. Torso angled forward in the theropod hunting posture. Tail extends behind, lighter and more active than larger theropods. Head forward and slightly elevated, alert. Breathing visible in the narrow torso.",
      "beat_2": "A breathing cycle begins with visible rib expansion. The torso lifts slightly as the chest fills. The head performs a clear lateral scan to the right — a quick, bird-like rotation that is noticeably faster than a T-Rex would manage. Weight shifts onto the left leg, which compresses visibly. The tail drifts left as an immediate counterbalance — quicker response than megafauna, but still weighted and physical. Forelimbs shift slightly with the weight change.",
      "beat_3": "The head completes its rightward scan and holds with focus locked — eyes fixed, neck taut and extended. A distinct blink occurs. The exhale compresses the torso visibly. Weight rocks back to center. The tail overshoots slightly on its leftward drift and begins a correction back to the right — a natural oscillation that shows the lighter tail mass. The body has a visible alive quality with multiple overlapping motions.",
      "beat_4": "The head reverses, performing a clear scan to the left — passing through center with visible momentum. The scan is deliberate and searching, not twitchy. A new inhale begins, expanding the ribs. Weight shifts to the right leg, compressing it clearly. The tail responds with a rightward drift, again slightly quicker than a large theropod. The forelimbs adjust their hang with the torso tilt.",
      "beat_5": "The head slows its leftward scan and begins returning to center with a deliberate settling motion. Weight redistributes evenly between both legs with visible settling. The tail decelerates and drifts back toward its neutral line. Breathing continues — the narrow torso shows each cycle clearly. The body settles into its balanced idle posture.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate Early Jurassic anatomy, medium-sized bipedal theropod, agile predator build, long balancing tail, bird-like alertness, realistic skin with fine scaling",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is visible, continuous, and lighter than megafauna",
      "tail acts as dynamic counterbalance",
      "alternating weight shifts between legs create visible rocking",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Dandakosaurus in neutral idle. Both feet planted. Hips centered. Torso forward in hunting posture. Tail level behind. Head alert and forward. Breathing visible.",
      "beat_2": "Weight shifts clearly to the right leg — the hip tilts visibly and the right thigh compresses. The left leg lightens, the body rocking onto the loaded side. The head drops into a slow downward scan, the lighter skull pulling the neck into a visible arc toward the ground. The tail lifts slightly on the left side to compensate for the hip tilt. Breathing continues with clear rib motion.",
      "beat_3": "The head reaches its lowest point in the downward scan. A quick blink occurs. The neck is clearly extended in its downward arc. The body holds its rightward lean. The tail has drifted to its full compensating position. Then the weight begins transferring — the hips shift visibly leftward, and the left leg starts compressing as it receives the load. The motion is continuous, never static.",
      "beat_4": "Weight now clearly on the left leg. The hip tilt has reversed. The head begins rising from its low scan, the neck pulling the skull upward with visible effort. The head simultaneously drifts laterally, creating a diagonal rising arc that reads clearly at projection scale. The tail responds to the new weight bias, drifting rightward. An inhale expands the narrow ribcage visibly.",
      "beat_5": "The head completes its rise and settles toward center with a deliberate nodding correction. Weight begins evening out between both legs — the hip tilt neutralizes with visible settling. The tail decelerates and returns toward its center line. The exhale compresses the torso. The body finds its balanced equilibrium with all motions overlapping in their returns.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate early theropod anatomy based on fossil evidence, medium-sized agile bipedal predator, balanced mass distribution, realistic skin texture with fine scales",
    "constraints": [
      "green screen background",
      "camera locked off",
      "hips remain perfectly centered in frame",
      "transition from walk-in-place into idle stance",
      "motion must show efficient deceleration, not heavy slowing",
      "no abrupt snapping or stopping",
      "tail acts as responsive stabilizer with minimal delay",
      "head shows slight reactive stabilization",
      "feet transition from sliding (walk) to fully planted (idle)",
      "no forward translation, treadmill illusion fades out smoothly"
    ],
    "beats": {
      "beat_1": "Dandakosaurus is in a steady walk-in-place cycle. One foot planted, the other mid-swing. Hips centered. Motion is rhythmic and efficient. Tail actively stabilizing. Head slightly alert.",
      "beat_2": "Deceleration begins. Step length shortens quickly compared to large theropods. The swing leg travels a reduced arc. The planted foot slides less. Cadence tightens and becomes more controlled. Tail adjusts rapidly to maintain balance.",
      "beat_3": "Reduced motion phase. The next step is shorter and more precise. Minimal compression occurs during foot plant. Sliding is significantly reduced. The head makes a small stabilizing micro-adjustment.",
      "beat_4": "Final step. The forward foot plants cleanly under the center of mass. The opposite foot steps in slightly to stabilize rather than completing a full stride. Sliding motion stops completely at the end of this beat. Tail makes a quick corrective counter movement.",
      "beat_5": "Settling + breathing takeover combined. Weight distributes evenly across both legs. The body stabilizes with almost no vertical drop. Tail settles quickly with minimal inertia. Light breathing resumes. The posture matches the idle stance while remaining alert.",
      "beat_return": "Match seamlessly into the first frame of the Dandakosaurus idle loop: identical hip position, stance, posture, head angle, tail alignment, lighting, and silhouette."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate early theropod anatomy based on fossil evidence, medium-sized agile bipedal predator, balanced mass distribution, realistic skin texture with fine scales",
    "constraints": [
      "green screen background",
      "camera locked off",
      "hips remain perfectly centered in frame",
      "transition from idle stance into walk-in-place motion",
      "motion begins with quick but controlled intent",
      "no abrupt snapping or exaggerated acceleration",
      "tail acts as responsive stabilizer with minimal delay",
      "head shows subtle awareness and micro-adjustments",
      "feet transition from planted to stepping with gradual treadmill slide",
      "no forward translation, treadmill illusion ramps in smoothly"
    ],
    "beats": {
      "beat_1": "Dandakosaurus is in a neutral idle stance. One foot slightly forward, the other back. Hips centered. Body angled slightly forward. Tail extended straight back as counterbalance. Head alert with subtle breathing visible.",
      "beat_2": "Intent phase begins quickly. Breathing tightens slightly. The torso leans forward just a bit more. Weight shifts onto the support leg. The head makes a small forward or lateral micro-adjustment. Tail reacts almost immediately with a small stabilizing correction.",
      "beat_3": "Commitment phase. Weight transfers fully onto the planted leg. The body compresses slightly but efficiently. The opposite leg unloads and prepares to lift. The hips remain locked in position. No treadmill sliding yet — pure preparation.",
      "beat_4": "First step begins. The unloaded leg lifts in a clean, efficient arc and moves forward. The planted foot begins a subtle backward slide, introducing the treadmill illusion. Tail counterbalances quickly with responsive motion. Head stabilizes after its micro-adjustment.",
      "beat_5": "First step plants cleanly. Weight transfers smoothly onto the new foot with minimal delay. The body rises slightly. The second step begins forming immediately, establishing a steady, efficient walking cadence. Sliding motion becomes consistent.",
      "beat_return": "Seamlessly enter the first full phase of the Dandakosaurus walk loop: identical hip position, stride phase, foot timing, tail alignment, head orientation, lighting, and motion rhythm."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate Early Jurassic anatomy, medium-sized bipedal theropod, agile predator, long balancing tail, bird-like alertness, realistic skin with fine scaling",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is visible, continuous, and reflects the animal's lighter agile build",
      "tail acts as dynamic counterbalance",
      "head motion is quick and nervous — bird-like wary alertness",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Dandakosaurus in neutral idle. Both feet planted. Hips centered. Torso forward. Tail level. Head alert and forward. Breathing visible.",
      "beat_2": "Alarm triggers. The head snaps to a clear lateral orientation toward an off-camera stimulus — a quick, nervous rotation faster than megafauna alerting. The eyes lock. The body immediately begins a visible rearward weight shift, loading the hindlimbs. The torso rises noticeably as the animal straightens from its hunting crouch into an alert upright posture. The tail drops slightly and drifts opposite the head turn as counterbalance. Breathing quickens visibly.",
      "beat_3": "Full wary alertness. The head holds its locked orientation, neck taut and extended toward the stimulus. The body is now clearly in a heightened posture — torso more upright than idle, weight loaded rearward onto compressed hindlimbs. The forelimbs draw inward. A sharp blink occurs. The tail has reached its counterbalance position and performs a quick corrective oscillation — the lighter tail mass creates a visible nervous tremor. Breathing is rapid and shallow but each cycle is visible.",
      "beat_4": "Reassessment. The head makes a distinct secondary snap — a quick re-orientation, slightly adjusting its angle on the stimulus as if tracking movement. The body holds its alert upright posture but a visible weight adjustment occurs between the two legs as the animal redistributes for potential flight. The tail performs another quick corrective drift. Breathing holds its elevated rate.",
      "beat_5": "Threat fades. The head begins a deliberate return toward center, slower than the initial snap. The torso settles back down from its alert height into the forward hunting crouch — a visible descent. Weight transfers forward again. The tail rises back to its level position. Breathing deepens and slows noticeably. The nervous energy visibly drains from the posture.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward, hunting crouch restored, weight balanced, tail level."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart Dandakosaurus, accurate Early Jurassic anatomy, medium-sized bipedal theropod, agile predator, long balancing tail, bird-like alertness, realistic skin with fine scaling",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "hips remain centered in frame",
      "no stepping or translation of the body through space",
      "both feet remain planted at all times",
      "motion is visible, continuous, and reflects bird-like curiosity",
      "tail acts as dynamic counterbalance",
      "head tilts are quick and deliberate like a bird examining something",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Dandakosaurus in neutral idle. Both feet planted. Hips centered. Torso forward in hunting posture. Tail level. Head forward and alert. Breathing visible.",
      "beat_2": "Curiosity sparks. The head performs a quick, distinct tilt to the right — a bird-like cock that is sharp and clear, one eye focusing downward toward a stimulus. The neck extends forward visibly, reaching toward the point of interest. Weight shifts clearly onto the forward-planted foot. The torso leans forward with a visible angle change. The tail lifts and drifts rearward, counterbalancing the forward lean. Breathing continues with visible rib motion.",
      "beat_3": "Investigation deepens. The head performs a quick corrective tilt to the opposite side — the left — giving the other eye a view. The motion is distinctly bird-like in its speed and precision. The neck extends further forward, clearly reaching. A sharp blink occurs between the tilts. The body leans more aggressively forward, weight heavily on the front foot with visible leg compression. The tail has risen higher and drifted further back to compensate.",
      "beat_4": "Peak engagement. The head straightens from its tilt and bobs downward once — a clear pecking investigation motion. The neck contracts slightly then extends again. The body holds its forward lean. Weight remains biased forward. The tail performs a lateral adjustment, drifting to one side with a quick correction — the lighter tail mass creates visible active balancing. Breathing is elevated with clear rapid rib motion.",
      "beat_5": "Interest fades. The head withdraws, pulling back from its extended reach. The neck retracts visibly. The torso settles back to its normal hunting angle — visible rearward weight transfer. The forward leg extends as it unloads. The tail lowers back to its level resting position. Breathing slows. A final blink occurs as the animal returns to passive alertness.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Workflow files
(none in sheet)

## Ankylosaurus

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely low-slung quadrupedal biomechanics, heavily armored body with osteoderms and keratinous scutes, dense muscular structure, slow tank-like herbivore gait, realistic pebbled skin and bony armor integration",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays perfectly centered in frame as if camera is tracking precisely",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "very short step length, extremely slow cadence",
      "extreme body mass with near-zero vertical bounce",
      "body remains low and stable, almost gliding horizontally",
      "armor plates (osteoderms) are rigid and fused to the body with no independent motion",
      "tail club is heavy and inertia-driven, minimal but purposeful sway",
      "no exaggerated limb lift – steps are shallow, weight-driven, and efficient"
    ],
    "beats": {
      "beat_1": "Ankylosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Torso is centered in frame. Front left and rear right feet are firmly planted beneath the body; front right and rear left are slightly back, all contacting the ground. Body mass is extremely low and wide, with weight distributed evenly across all limbs. Head is low and forward, neck thick and stable. Armor plating is rigid and integrated. Tail extends straight back with the club resting level, acting as a counterbalance. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight shifts slowly and heavily onto the planted front left and rear right feet. Rear left foot lifts minimally, barely clearing the ground, and moves forward in a short, dragging step. Planted feet slide subtly backward beneath the body in a controlled treadmill motion. Skin compresses under weight; limbs show subtle muscular tension. The torso remains completely stable with almost no vertical displacement. Armor remains rigid with no secondary motion.",
      "beat_3": "Rear left foot plants forward with a heavy, grounded contact. Front right foot lifts next, moving forward in a short, efficient step with minimal height. The remaining planted feet continue a slow backward slide. The body mass stays centered and low, with no rocking. Head shows only slight forward inertia. Tail club subtly compensates with a very small lateral stabilization movement – slow, heavy, deliberate.",
      "beat_4": "Weight transfers onto the newly planted rear left and front right feet. Rear right foot lifts and advances slightly forward with a restrained, low arc. Planted feet continue their controlled backward slide. The Ankylosaurus remains extremely stable – no bounce, no sway in the torso. Armor reads as a single solid mass. Motion is driven by weight, not momentum.",
      "beat_5": "Rear right foot plants forward, completing the slow alternating rhythm. Front left foot begins a short forward step to restore the original stagger. The treadmill illusion continues via subtle backward foot sliding. Tail club returns toward its neutral alignment with slight inertial delay. Head and neck settle back into their original forward orientation.",
      "beat_return": "Return seamlessly – pixel for pixel – to the exact pose from Beat 1: identical torso position centered in frame, identical foot placements and stagger, identical weight distribution, head angle, tail club orientation, armor silhouette, lighting, and proportions, forming a perfectly looping animation."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body with osteoderms, tail club as primary weapon, dense muscular structure, realistic pebbled skin and bony armor",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "armor plates and osteoderms remain rigid",
      "body sits extremely low — this is a living tank",
      "tail club drifts with heavy pendulum inertia",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Ankylosaurus in neutral idle on green screen. All four feet planted in a wide stable stance. Body mass extremely low and wide between the limbs. Head low and forward. Armor rigid across the entire dorsal surface. Tail extends back with the club resting level. Breathing visible as the armored flanks expand.",
      "beat_2": "A deep breath cycle begins. The armored flanks expand visibly outward — the rigid osteoderms shift as the underlying body swells. The belly visibly descends slightly under the mass. A lateral weight bias develops toward the left side — the left legs compress more deeply while the right side lightens. The head begins a slow, heavy lateral drift to the right, the armored skull moving with ponderous inertia. The tail club begins a lazy drift leftward.",
      "beat_3": "Breathing reaches peak. The flanks are at maximum expansion. The head completes its rightward drift — a clear change from its starting position. A slow, heavy blink occurs behind the armored brow. The tail club continues its leftward pendulum, visibly out of phase with the head motion. The weight bias holds on the left side. The armor catches shifting light across the dorsal plates as the body mass settles under the breath hold.",
      "beat_4": "Exhale begins. The flanks contract visibly, the osteoderms settling back. The weight bias reverses — load transfers through center to the right side with visible settling in the right limbs. The head begins its ponderous return leftward. The tail club reverses direction with heavy delayed momentum, beginning its rightward swing. Every motion reads as enormously heavy and deliberate.",
      "beat_5": "Exhale completes. The head settles back toward center with a final weighted correction. Weight evens out across all four limbs with visible redistribution. The tail club decelerates in its rightward swing and settles toward level. A new breath begins in the flanks, keeping them in constant motion. The body reads as a massive, breathing, living fortress.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body with osteoderms, tail club, dense muscular structure, realistic pebbled skin and bony armor",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "armor remains rigid",
      "tail club pendulum is the primary motion driver",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Ankylosaurus in neutral idle. All four feet planted wide. Body extremely low. Head forward. Armor rigid. Tail club level. Breathing visible.",
      "beat_2": "The tail club initiates a slow, heavy pendulum swing to the right. The mass of the club pulls visibly — the rear hips shift in response, creating a clear lateral sway in the hindquarters. The armored body absorbs the motion, transmitting it forward as a visible ripple of weight redistribution. The head drifts slightly left in compensation. Breathing expands the flanks outward with clear osteoderm displacement.",
      "beat_3": "The tail club reaches its rightward extent and pauses with visible momentum absorption — the heavy mass decelerates. The hip sway holds at its peak. A deliberate blink occurs. The head has drifted to its full leftward compensating position. The breathing cycle peaks. The whole body reads as a heavy pendulum system with the tail driving everything. Weight is biased onto the right legs.",
      "beat_4": "The tail club reverses, swinging left with heavy gathering momentum. The hips sway back through center and continue leftward. Weight transfers clearly to the left legs. The head compensates with a rightward drift. The exhale contracts the flanks visibly. The motion is continuous — as one part completes its arc, another is mid-swing. Nothing is static.",
      "beat_5": "The tail club decelerates on its leftward swing. The hips begin settling back toward center. The head returns toward its forward-facing rest. Weight redistributes evenly across all four limbs with visible settling. The tail club eases back toward level. A new inhale begins. The whole system damps down toward equilibrium.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body, realistic pebbled skin with osteoderms",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains centered in frame",
      "transition from walk-in-place into idle stance",
      "no abrupt stopping motion",
      "motion must show gradual deceleration and weight settling",
      "armor remains completely rigid",
      "tail movement is slow and inertia-driven",
      "feet transition from treadmill sliding to fully planted",
      "no popping or snapping between poses"
    ],
    "beats": {
      "beat_1": "Ankylosaurus is in the final phase of its walk-in-place cycle. One diagonal pair of feet is planted, the others mid-transition. Motion is still active but slowing slightly.",
      "beat_2": "Step length reduces. The next step is shorter and heavier. The planted feet slide less than before. The body begins to settle lower as forward momentum decreases. Tail continues counterbalance but with reduced amplitude.",
      "beat_3": "Final step occurs. One foot plants more firmly than previous steps, signaling the end of locomotion. The remaining feet adjust slightly into a stable four-point stance. Sliding motion stops completely. The body compresses downward under full weight.",
      "beat_4": "Post-step settling phase. The torso sinks subtly into the limbs as weight fully transfers evenly across all four feet. A slight secondary weight shift occurs — a micro adjustment between front and rear limbs. Tail lags behind and then settles.",
      "beat_5": "Breathing takes over as the primary motion. Ribcage begins a slow expansion. Head lowers slightly into a relaxed position. The body transitions fully into the idle state.",
      "beat_return": "Match seamlessly into the first frame of the Ankylosaurus idle loop: identical stance, weight distribution, head position, tail alignment, and posture."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body, realistic pebbled skin with osteoderms",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains centered in frame",
      "transition from idle stance into walk-in-place motion",
      "motion begins gradually with visible intent",
      "armor remains completely rigid",
      "tail movement is slow and inertia-driven",
      "feet transition from fully planted to controlled stepping with treadmill slide",
      "no abrupt acceleration",
      "no popping or snapping between poses"
    ],
    "beats": {
      "beat_1": "Ankylosaurus is in a neutral idle stance. All four feet planted. Slow breathing is visible. Body is relaxed and stable. This matches the idle loop starting pose exactly.",
      "beat_2": "A subtle intent phase begins. Breathing pauses slightly or becomes shallower. A small forward weight bias appears. The head makes a minimal forward adjustment. The tail reacts with a delayed micro shift.",
      "beat_3": "Weight begins transferring onto one diagonal pair of limbs (front left and rear right). The body compresses slightly under this shift. The opposite limbs begin to unload. No stepping yet — just commitment to movement.",
      "beat_4": "First step begins. One foot lifts minimally and moves forward in a short, heavy motion. The other planted feet begin a very subtle backward slide, introducing the treadmill illusion. Tail counterbalance begins slowly.",
      "beat_5": "First step plants firmly. Weight transfers onto the new position. The second step begins to form with slightly increased rhythm. The body transitions into the established walk cadence. Sliding motion becomes consistent.",
      "beat_return": "Seamlessly enter the first full cycle of the Ankylosaurus walk loop: identical gait phase, foot placement timing, torso position, and motion rhythm."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body with osteoderms, tail club as primary weapon, dense muscular structure, realistic pebbled skin and bony armor integration",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "armor plates and osteoderms remain rigid",
      "tail club shifts into ready position but does not swing",
      "defensive posture is hunkering DOWN — body drops lower",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Ankylosaurus in neutral idle. All four feet planted in wide stable stance. Body extremely low and wide. Head low and forward. Armor rigid across dorsal surface. Tail club resting level. Breathing visible.",
      "beat_2": "Defensive awareness triggers. The head begins a clear, heavy lateral turn toward an off-camera stimulus — the entire armored front end rotates, not just the neck. The body visibly drops lower as the legs begin flexing into a deeper crouch. The armored back presents more prominently as the body compresses downward. The tail club lifts distinctly from its resting position and drifts to one side, moving into a ready alignment. Breathing becomes rapid and shallow but clearly visible.",
      "beat_3": "Full defensive hunker. The body has dropped to its lowest point — limbs are clearly more flexed than idle, the armored shell is now closer to the ground and reads as an impenetrable dome. The head tucks downward, presenting the thick armored skull plate rather than the eyes — a clear protective posture. The tail club has repositioned to a definite ready angle, elevated and offset to one side, prepared for a sweeping strike. Weight is spread as broadly as possible across all four limbs. A heavy blink occurs behind the armored brow.",
      "beat_4": "Holding the fortress. The head makes a distinct corrective turn, maintaining orientation toward the threat through the armored eye slots. The body holds its deep hunker — the legs remain flexed, the armor presented. The tail club performs a weighted settling adjustment, the heavy mass shifting with clear inertia into its final ready position. Breathing is visible as rapid shallow pulses in the lower flanks beneath the armor. The animal reads as an immovable armored mass poised to strike.",
      "beat_5": "Threat diminishes. The body begins rising visibly from its deepest crouch — legs extending, the armored dorsal surface lifting. The head eases upward, the eyes becoming visible again above the skull plate. The tail club begins descending from its ready position with heavy, deliberate gravity. Weight shifts back toward its neutral even distribution. Breathing deepens and slows. The tension visibly drains from the posture.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Body at neutral height, head forward, tail club level, breathing steady."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart Ankylosaurus, accurate Late Cretaceous anatomy, extremely heavy quadrupedal herbivore, low-slung armored body with osteoderms, tail club, dense muscular structure, realistic pebbled skin and bony armor",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "armor remains rigid",
      "curiosity is minimal for this animal — it is not very interested in stimuli",
      "head turn is the primary motion — body follows only slightly",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Ankylosaurus in neutral idle. All four feet planted wide. Body extremely low. Head forward. Armor rigid. Tail club level. Breathing visible.",
      "beat_2": "Mild curiosity registers. The head begins a slow, heavy lateral turn toward an off-camera stimulus. The motion is ponderous — the armored skull rotates with enormous inertia, dragging the front of the body into a slight following twist. Weight shifts visibly to the side the head is turning toward. The tail club drifts in the opposite direction as a passive counterbalance. Breathing continues with clear flank expansion. The body does not crouch — this is not a threat.",
      "beat_3": "The head reaches its full turned position — a clear lateral orientation. The armored brow hovers as the animal regards the stimulus with evident disinterest. A slow, heavy blink occurs. The body has followed slightly into the turn, creating a visible torso twist. Weight holds on the turned side. The tail club rests in its counterbalance position. The animal looks, but does not care much. Breathing continues.",
      "beat_4": "Holding its look. The head makes a small deliberate adjustment — a slight upward tilt as if getting one final view. The body holds its lazy twist. The tail club drifts with a slow pendulum correction. Breathing visibly expands and contracts the armored flanks. The animal maintains the look for a beat longer than expected, then the head begins its ponderous return. Weight starts transferring back through center.",
      "beat_5": "The head completes its heavy return to forward-facing. Weight redistributes evenly across all limbs with visible settling. The torso twist unwinds. The tail club drifts back toward center with delayed inertia. Breathing deepens. The animal has assessed and dismissed the stimulus — back to baseline with visible physical resolution.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Workflow files
(none in sheet)

## Triceratops

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, robust quadrupedal biomechanics, front-heavy mass distribution due to large skull and frill, powerful herbivore gait, realistic skin texture with keratinous beak, horns, and frill structure",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays perfectly centered in frame as if camera is tracking precisely",
      "no net forward translation of the body through space (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground moving under the body",
      "short-to-moderate step length, slow but purposeful cadence",
      "heavy body weight with slight but controlled vertical movement",
      "front limbs carry more weight than rear limbs",
      "frill and horns are rigid structures but show subtle inertial response with body motion",
      "tail acts as light counterbalance with minimal sway",
      "no exaggerated bounce or cartoon motion"
    ],
    "beats": {
      "beat_1": "Triceratops begins in a neutral WALK-IN-PLACE stance on green screen. Torso is centered in frame. Front left and rear right feet are planted firmly beneath the body; front right and rear left slightly back. The body leans slightly forward due to the heavy skull and frill. Head is low and forward-facing. Frill and horns aligned and stable. Tail extends straight back with a slight downward angle. This is the exact reference pose the loop will return to.",
      "beat_2": "Weight shifts forward and onto the planted front left and rear right feet with a noticeable but controlled forward bias. Rear left foot lifts with a natural arc and steps forward a short distance. Planted feet slide subtly backward beneath the body to maintain the treadmill illusion. There is a slight vertical compression as weight settles. Head dips very slightly with the transfer, and the frill follows with minimal inertial lag.",
      "beat_3": "Rear left foot plants firmly. Front right foot lifts and steps forward in a controlled stride. The remaining planted feet continue a gentle backward slide. The torso remains centered, but there is a subtle forward-driven motion in the upper body. Head and frill exhibit slight inertia – not floppy, but with a realistic delayed follow-through. Tail adjusts subtly to maintain balance.",
      "beat_4": "Weight transfers onto the newly planted rear left and front right feet. Rear right foot lifts and advances forward with a moderate but grounded step. Planted feet continue their backward slide. The body shows a small, controlled vertical oscillation consistent with a heavy animal in motion. Frill remains stable but not perfectly locked – slight settling occurs after each weight shift.",
      "beat_5": "Rear right foot plants forward. Front left foot begins to lift and step forward to re-establish the original stagger. The treadmill illusion continues with subtle backward sliding of planted feet. Head and frill return toward their neutral orientation. Tail stabilizes with a minimal counter movement.",
      "beat_return": "Return seamlessly – pixel for pixel – to the exact pose from Beat 1: identical torso position centered in frame, identical foot placement and stagger, same forward weight bias, identical head angle, frill alignment, tail orientation, lighting, and silhouette, forming a perfect loop."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, massive front-heavy quadruped, prominent frill and three horns, powerful build with heavy skull, thick columnar limbs, realistic skin with horn keratin and frill vasculature",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "frill is rigid bone but catches light as head moves",
      "front-heavy weight distribution — forelimbs bear more load",
      "horns move only with head — they are fixed to the skull",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Triceratops in neutral idle on green screen. All four feet planted firmly. Body mass biased forward — forelimbs bear noticeably more weight. Head is held level, the heavy skull with frill and horns balanced by powerful neck muscles. Tail hangs behind, shorter and lighter than the front end. Breathing visible in the barrel chest.",
      "beat_2": "A deep breath expands the massive barrel chest visibly outward. The torso lifts with the inhale. The heavy skull begins a slow lateral drift to the left — the frill catches a new angle of light as it turns, creating a visible shift in the reflections across the bony surface. Weight shifts toward the left forelimb, which compresses visibly under the combined head and torso mass. The tail begins a lazy rightward drift. Skin folds shift across the powerful neck.",
      "beat_3": "Breathing peaks. The head reaches its leftward extent — the frill is now clearly presented at a new angle. The horns have tracked with the head turn, pointing left of center. A heavy blink occurs. The right forelimb has lightened visibly as weight concentrates left. The tail continues its rightward drift, counterbalancing the head. The exhale begins, the barrel chest visibly contracting. The whole animal reads as enormously front-heavy and alive.",
      "beat_4": "The head begins its ponderous return rightward. The frill sweeps through its arc, catching shifting light. Weight transfers through center toward the right forelimb, which now compresses. The left forelimb extends as it unloads. The tail reverses direction with heavy inertia. A new inhale begins, expanding the chest. The neck muscles flex visibly under the heavy skull as it traverses.",
      "beat_5": "The head settles back toward its forward-facing position with a deliberate corrective nod — the heavy skull dropping slightly then stabilizing. Weight evens out across the forelimbs. The frill returns to its neutral lighting angle. The tail decelerates and drifts back toward center. Breathing continues with clear visible cycles. The body finds its resting balance.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, massive front-heavy quadruped, prominent frill and three horns, powerful build with heavy skull, thick columnar limbs, realistic skin with horn keratin and frill vasculature",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "frill catches light dynamically as head shifts",
      "weight rocks between front and rear to create visible sway",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Triceratops in neutral idle. All four feet planted. Front-heavy weight distribution. Head level, frill steady. Horns forward. Tail behind. Breathing visible in barrel chest.",
      "beat_2": "A front-to-back weight transfer begins. The animal rocks visibly rearward — the forelimbs extend slightly as they lighten, the hindlimbs compress as they take load. The head lifts noticeably as the front end lightens, the frill rising and catching overhead light across its broad surface. The tail dips slightly from the rearward load. Breathing expands the chest during the weight shift, amplifying the visual motion. The horns track upward with the head lift.",
      "beat_3": "The rearward rock reaches its peak. The head is now clearly higher than idle — the frill presents prominently, lit from a new angle. A deliberate blink occurs. The hindlimbs are at maximum compression. Then the rock begins reversing — weight transfers forward. The head starts to descend. The tail lifts slightly as the rear unloads. The motion is continuous and pendular, never pausing.",
      "beat_4": "The forward rock reaches its peak. Weight is heavily on the forelimbs, which are clearly compressed. The head has lowered below its idle position — the frill angles forward and downward, catching new shadows. The horns point slightly more toward the ground. The tail is lifted at its highest. A deep exhale contracts the barrel chest visibly. The neck muscles show visible engagement holding the heavy skull in its lowered position.",
      "beat_5": "The pendular rocking dampens. Weight redistributes toward neutral balance. The head rises back toward level, the frill returning to its resting angle. The tail settles. Both sets of limbs return to their baseline compression. Breathing continues with visible chest expansion. The animal finds its equilibrium through the final settling motion.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, large quadrupedal herbivore with heavy skull and frill, forward-weighted stance, realistic skin texture",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains perfectly centered in frame",
      "transition from walk-in-place into idle stance",
      "motion must show front-heavy deceleration and controlled stopping",
      "no abrupt halts or snapping",
      "front limbs absorb most of the stopping force",
      "frill follows motion with slight inertia",
      "tail movement minimal and delayed",
      "feet transition from sliding to fully planted"
    ],
    "beats": {
      "beat_1": "Triceratops is in a steady walk-in-place cycle. Front limbs lead the motion. The body has a slight forward bias. Frill stable with subtle motion.",
      "beat_2": "Deceleration begins. Step length shortens. The front limbs begin to absorb more load. The head dips slightly as braking begins. Sliding reduces gradually.",
      "beat_3": "Reduced motion phase. Steps become shorter and more controlled. The shoulders compress more noticeably under weight. The rear limbs follow with reduced stride. Frill shows slight inertial settling.",
      "beat_4": "Final step. A front limb plants firmly under the body, absorbing the majority of stopping force. The rear limbs step in slightly to stabilize. Sliding stops completely. The body settles forward briefly before stabilizing.",
      "beat_5": "Settling + breathing takeover combined. The body redistributes weight across all four limbs. The torso rises slightly from compression. The frill settles into alignment. Slow breathing resumes, returning to the idle posture.",
      "beat_return": "Match seamlessly into the first frame of the Triceratops idle loop: identical stance, head angle, frill alignment, weight distribution, lighting, and silhouette."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, large quadrupedal herbivore with massive skull and frill, forward-weighted stance, realistic skin texture with keratinous beak and horns",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains perfectly centered in frame",
      "transition from idle stance into walk-in-place motion",
      "motion begins with forward weight bias and shoulder-driven movement",
      "no abrupt acceleration or snapping",
      "front limbs carry more load than rear limbs",
      "frill and horns are rigid with subtle inertial response",
      "tail movement minimal and secondary",
      "feet transition from planted to stepping with gradual treadmill slide"
    ],
    "beats": {
      "beat_1": "Triceratops stands in a neutral idle stance. All four feet planted. Body slightly angled forward due to skull weight. Head low and forward. Frill aligned and stable. Slow breathing visible.",
      "beat_2": "Intent phase begins. Breathing tightens slightly. The body leans subtly forward, increasing load on the front limbs. The head dips slightly. The frill follows with a faint inertial delay. No stepping yet.",
      "beat_3": "Commitment phase. Weight shifts more strongly onto the front limbs. The shoulders compress slightly. Rear limbs begin to unload. The body is clearly preparing to move forward.",
      "beat_4": "First step begins. A front limb initiates the motion with a short, grounded step. Rear limbs follow with slight delay. The planted feet begin subtle backward sliding, introducing the treadmill illusion. The frill lags slightly behind head movement.",
      "beat_5": "First step plants firmly. Weight transfers forward. The rear limbs engage more actively. A steady walking rhythm begins forming. Sliding motion becomes consistent. The body stabilizes into a forward-driven gait.",
      "beat_return": "Seamlessly enter the first full phase of the Triceratops walk loop: identical torso position, gait phase, foot timing, frill alignment, and motion rhythm."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, massive front-heavy quadruped, prominent frill and three horns, powerful build with heavy skull, thick columnar limbs, realistic skin with horn keratin and frill vasculature",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "defensive posture means head LOWERS to present horns and frill as a shield",
      "frill catches dramatic light as it tilts forward",
      "this is a charge-ready display — weight loads forward",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Triceratops in neutral idle. All four feet planted. Front-heavy weight distribution. Head level, frill upright, horns forward. Tail behind. Breathing visible.",
      "beat_2": "Threat detected. The head begins a clear, powerful downward drop — the massive skull lowers visibly, driven by the thick neck muscles. The frill tilts forward as the head descends, presenting its broad surface as a shield. The horns track downward into an aggressive forward-pointing angle. Weight surges forward onto the forelimbs, which compress heavily under the combined mass. The shoulders visibly bunch with muscular tension. The tail lifts as the rear lightens. Breathing quickens with visible chest motion.",
      "beat_3": "Full threat display. The head has dropped to its lowest point — the horns now point directly forward at charge height. The frill presents at maximum intimidation angle, its broad surface catching dramatic light and casting shadow. The forelimbs are deeply compressed under the enormous forward weight bias. The shoulder muscles are visibly taut, bunched and ready. The animal reads as a biological battering ram locked and loaded. A heavy, deliberate blink occurs — slow and unflinching. The tail holds elevated behind. Breathing is deep and forceful, the barrel chest heaving.",
      "beat_4": "Holding the display. The head makes a distinct lateral adjustment — a slow, powerful sweep of the horns to one side as if tracking the threat. The frill sweeps through its arc, shadows shifting across its surface. The weight holds forward — the forelimbs remain deeply loaded. The shoulders maintain their bunched tension. The tail performs a weighted corrective drift opposite the head sweep. Breathing continues with visible force.",
      "beat_5": "Threat recedes. The head begins to rise — a slow, heavy lift powered by the massive neck muscles. The frill tilts back toward its upright resting angle. The horns rise from charge height back toward neutral. Weight transfers rearward off the forelimbs, which visibly extend as they unload. The shoulders relax, losing their bunched tension. The tail descends back toward its resting height. Breathing slows and deepens. The display visibly unwinds.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head level, frill upright, horns forward, weight at baseline distribution, breathing steady."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart Triceratops, accurate Late Cretaceous anatomy, massive front-heavy quadruped, prominent frill and three horns, powerful build with heavy skull, thick columnar limbs, realistic skin with horn keratin and frill vasculature",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "curiosity means head LIFTS — frill catches light from above",
      "relaxed, non-aggressive investigation",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Triceratops in neutral idle. All four feet planted. Front-heavy weight distribution. Head level, frill upright. Horns forward. Tail behind. Breathing visible.",
      "beat_2": "Curiosity initiates. The head lifts noticeably — the heavy skull rising on the powerful neck, the frill tilting backward and catching overhead light across its broad surface. The horns angle upward. The motion is relaxed and investigative, no tension in the shoulders. Weight shifts slightly rearward as the heavy head rises, the hindlimbs taking more load with visible compression. The forelimbs lighten and extend slightly. The tail dips in response to the rearward shift. Breathing continues with visible barrel chest expansion.",
      "beat_3": "The head reaches its peak height and begins a clear lateral turn toward an off-camera stimulus. The frill sweeps through its arc at the elevated angle, dramatically catching and reflecting light across its surface — this is the most visually striking moment. A relaxed blink occurs. The horns track with the head turn, now pointing up and to the side. Weight has shifted rearward and laterally, creating a visible diagonal bias. The tail drifts opposite the head turn as counterbalance.",
      "beat_4": "Sustained gentle interest. The head performs a slight upward tilt from its turned position — as if examining something above eye level. The frill angle changes, catching a new lighting pattern. The neck is visibly extended and engaged but without the muscular tension of a threat display. Weight holds in its shifted configuration. Breathing continues with clear rib motion. The tail holds its counterbalance position with a slow weighted drift.",
      "beat_5": "Interest fades. The head begins descending and returning to center — a slow, heavy arc powered by gravity working with the neck muscles. The frill tilts forward as the head drops, returning to its resting angle, the lighting returning to baseline. Weight transfers forward again as the heavy skull lowers — the forelimbs compress as they receive the returning load. The tail rises as the rear unloads. The horns settle back to their forward-pointing neutral. Breathing deepens.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head level, frill at rest, weight forward, breathing steady."
    }
  }
}
```

### Workflow files
(none in sheet)

## Sauropod

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod dinosaur, accurate long-necked herbivore anatomy, massive quadrupedal body, columnar limbs, realistic skin folds, subtle muscle and weight deformation",
    "constraints": [
      "green screen background",
      "camera locked off, no movement",
      "torso remains perfectly centered in frame",
      "no net forward translation (treadmill illusion)",
      "extremely slow cadence",
      "feet exhibit minimal lift, more like grounded placement",
      "motion driven by weight transfer, not stepping",
      "neck acts as major counterbalance with slow controlled motion",
      "tail follows with long delayed inertia chain",
      "no bouncing, no lightness, no fast motion"
    ],
    "beats": {
      "beat_1": "Sauropod is in a stable mid-walk phase. One forelimb and the opposite hind limb are bearing most of the weight. The torso hangs heavily between the limbs. Neck extends forward with a slight downward angle. Tail extends back, already mid-swing from previous inertia. The entire system feels slow and continuous.",
      "beat_2": "Weight begins shifting forward and laterally across the supporting limbs. A hind foot lifts minimally – barely clearing the ground – and begins moving forward in a shallow arc. The planted limbs compress slightly under load. The torso dips almost imperceptibly. The neck subtly counter-moves upward and slightly opposite the weight shift. The tail continues its delayed motion, lagging behind the torso.",
      "beat_3": "The hind foot places down gently but firmly, more like setting weight than stepping. As it contacts, the body mass transfers onto it. A forelimb begins to unload and prepares to move. The torso rises slightly from the previous compression. The neck now transitions through center, beginning a slow opposing sway. The tail’s motion continues as a delayed wave, not synchronized with the body.",
      "beat_4": "The forelimb lifts in a controlled, low arc and moves forward. The newly planted hind limb now bears more load. The torso subtly shifts forward and slightly upward. The planted feet slide gently backward to maintain the treadmill illusion. The neck dips forward slightly with the new weight distribution. The tail continues trailing motion, still catching up to previous body shifts.",
      "beat_5": "The forelimb plants and accepts weight. The body settles slightly downward into all four limbs again. A new lateral shift begins forming, completing the cycle. The neck eases into a new counterbalanced position, smooth and continuous. The tail completes one phase of its delayed swing, never fully aligning with the torso, maintaining a constant offset of motion.",
      "beat_return": "The cycle loops seamlessly into Beat 1, maintaining continuous motion with no visible reset. Torso position, limb timing, neck phase, and tail inertia align perfectly for a continuous walk."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod, accurate Late Jurassic anatomy, enormous long-necked quadruped, columnar limbs, massively long neck and tail, barrel torso, realistic skin with wrinkled texture and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is extremely slow but clearly visible — everything moves with enormous inertia",
      "neck is the primary motion element — long pendular sweeps",
      "tail mirrors neck as counterbalance with heavy delay",
      "columnar limbs compress and extend visibly under weight shifts",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Sauropod in neutral idle on green screen. All four columnar limbs planted. Torso centered — an enormous barrel. The extremely long neck extends forward and slightly upward in a relaxed arc. The equally long tail extends behind as counterbalance. Breathing visible as the massive barrel torso expands.",
      "beat_2": "A breathing cycle begins — the enormous barrel torso expands visibly in all directions. The skin stretches across the ribcage with clear fold displacement. The neck begins a slow, sweeping lateral drift to the left — an enormous arc that takes the full beat to develop, the head traveling a visible distance. Weight shifts toward the left limbs, which compress under the redistributed tonnage. The right limbs extend slightly as they lighten. The tail begins drifting rightward as a delayed counterbalance — it lags well behind the neck.",
      "beat_3": "The neck reaches its leftward extent — the head has traversed a clearly visible arc from center. The enormous mass of the neck creates visible tension in the shoulder region. Breathing peaks, the barrel torso at maximum expansion. A slow, heavy blink occurs on the distant head. The tail is still traveling rightward, significantly out of phase with the neck — the delay creates a beautiful wave of motion from head to tail. Weight holds on the left limbs.",
      "beat_4": "The neck begins its ponderous return toward center, the head sweeping back through a visible rightward arc. The motion takes the entire beat — nothing is rushed with this scale. The exhale begins, the torso contracting visibly. Weight transfers back through center. The tail reaches its rightward peak and begins reversing, still lagging. The skin folds shift and resettle across the enormous flanks. Every part of the body is in motion but at staggered phases.",
      "beat_5": "The neck approaches center, decelerating with visible inertia. The head settles forward with a deliberate nod. Weight redistributes evenly across all four columnar limbs with visible settling. The tail is still completing its return, the tip arriving last — the wave of motion finally resolving. A new breath begins. The body finds its equilibrium.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod, accurate Late Jurassic anatomy, enormous long-necked quadruped, columnar limbs, massively long neck and tail, barrel torso, realistic skin with wrinkled texture and compression folds",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is extremely slow but clearly visible",
      "neck performs vertical browsing arc rather than lateral sweep",
      "tail acts as pendular counterweight",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Sauropod in neutral idle. All four columnar limbs planted. Barrel torso centered. Neck forward in relaxed arc. Tail behind as counterbalance. Breathing visible.",
      "beat_2": "The neck begins a slow, enormous downward arc — the head descending as if browsing toward the ground. The arc is clearly visible, the head dropping through a significant vertical range. The enormous neck mass pulls the front of the body forward and down, loading the forelimbs with visible compression. The rear limbs lighten and extend slightly. The tail rises in response to the forward weight shift, lifting visibly from its resting angle. Breathing expands the barrel torso. Skin folds shift across the base of the neck.",
      "beat_3": "The head reaches its lowest point in the browsing arc — clearly below its idle position. The neck is in a visible downward curve. A slow heavy blink occurs. The forelimbs are at maximum compression under the forward weight. The tail has risen to its highest compensating angle. The barrel torso is at peak breath expansion. The whole animal reads as an enormous cantilevered system with visible physics.",
      "beat_4": "The neck begins rising — a slow, powerful lift of the enormous head back upward. The motion takes the full beat to develop, each degree of rise clearly visible. Weight transfers rearward as the head rises — the forelimbs visibly extend while the rear limbs compress. The tail descends from its elevated position with heavy delayed response. The exhale contracts the barrel torso. Skin folds resettle as the body redistributes.",
      "beat_5": "The head reaches idle height and the neck settles into its resting arc with a visible final adjustment — the enormous neck oscillating once before finding equilibrium. Weight redistributes evenly across all limbs with clear settling. The tail completes its descent to level, arriving after the head has already settled. A new breath begins. The staggered timing creates continuous motion throughout.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod dinosaur, accurate long-necked herbivore anatomy, massive quadrupedal body, columnar limbs, realistic skin folds, subtle muscle and weight deformation",
    "constraints": [
      "green screen background",
      "camera locked off, no movement",
      "torso remains perfectly centered in frame",
      "transition from walk-in-place into idle stance",
      "extremely slow deceleration",
      "no abrupt stopping or snapping",
      "feet transition from subtle treadmill sliding to fully planted gradually",
      "neck motion continues smoothly through transition",
      "tail maintains long delayed inertia beyond body stop",
      "no visible stepping arcs — movement is weight transfer"
    ],
    "beats": {
      "beat_1": "Sauropod is in a steady walk-in-place cycle. One forelimb and opposite hind limb are bearing weight. Neck is mid-sway, moving slowly in counterbalance. Tail is in a delayed phase behind the torso. Motion is continuous and heavy.",
      "beat_2": "Deceleration begins subtly. Step length reduces slightly. A hind limb begins its next placement with an even lower lift than before. Planted feet slide less. The torso dips slightly under weight transfer. Neck continues its motion uninterrupted. Tail lags further behind, maintaining its delayed wave.",
      "beat_3": "Reduced motion phase. The next step is shorter and slower. The foot places gently rather than stepping. The body shows a slightly deeper compression during load. Sliding continues but is diminishing. Neck begins to reduce its amplitude slightly, but does not stop. Tail continues its delayed movement independently.",
      "beat_4": "Final placement phase. A forelimb and hind limb settle into a stable, evenly spaced stance. No distinct ‘last step’ impact — instead, movement transitions into full weight distribution. Sliding motion fades out completely. The torso sinks slightly into the limbs. Neck continues drifting through its motion. Tail continues moving, still out of phase with the body.",
      "beat_5": "Settling + breathing takeover. The body stabilizes fully across all four limbs. Breathing begins to emerge clearly — ribcage expands subtly and lifts the torso slightly. Neck transitions into slower, more minimal drift. Tail continues a final delayed movement, gradually easing into a slower rhythm but never fully stopping.",
      "beat_return": "Match seamlessly into the first frame of the idle loop. Neck curvature, torso volume, tail phase, limb compression, and posture must align perfectly for a continuous transition into idle."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod dinosaur, accurate long-necked herbivore anatomy, massive quadrupedal body, columnar limbs, realistic skin folds, subtle muscle and weight deformation",
    "constraints": [
      "green screen background",
      "camera locked off, no movement",
      "torso remains perfectly centered in frame",
      "transition from idle stance into walk-in-place motion",
      "extremely gradual motion onset",
      "no abrupt initiation, snapping, or visible push-off",
      "all four feet begin fully planted",
      "feet transition from full planted support to low-placement stepping with gradual treadmill sliding",
      "neck begins intent before limb motion becomes visible",
      "tail remains in long delayed inertia and joins locomotion last",
      "motion driven by weight transfer, not obvious stepping"
    ],
    "beats": {
      "beat_1": "Sauropod stands in a stable idle stance. All four feet are firmly planted. The torso hangs heavily between the limbs. Neck extends forward with a gentle natural curve. Tail extends back with slight sag and ongoing residual drift. Slow breathing is visible through subtle ribcage expansion and contraction. This matches the idle loop exactly.",
      "beat_2": "Intent begins almost imperceptibly. The breathing rhythm tightens slightly and the torso develops a faint forward and lateral weight bias. The neck initiates the first visible change: a slow, subtle forward-reaching drift with a slight counter-curve near the base, as if the body is preparing to organize motion beneath it. The feet remain planted. The tail continues its delayed drift and does not yet respond to the new intent.",
      "beat_3": "Commitment phase. Weight transfers more clearly across a support pair of limbs. One limb begins to unload, but only minimally — there is no obvious lift yet. The torso compresses slightly into the planted pillars. The neck continues its slow forward-led motion and passes through a more centered balancing position. The first hint of treadmill motion begins at the planted feet, extremely subtle and barely perceptible. The tail is still responding mostly to previous motion, not yet fully to the new gait.",
      "beat_4": "First step emerges. The unloading limb lifts only slightly from the ground and moves forward in a shallow, placement-oriented arc. The supporting feet now begin a gentle backward slide, establishing the treadmill illusion. The body does not lurch; instead, mass redistributes slowly through the torso and down the planted limbs. The neck dips and advances slightly in counterbalance to the new load path. The tail begins to acknowledge the locomotion change with a very delayed, low-amplitude shift.",
      "beat_5": "First planted step accepts weight. The lifted limb settles into contact with a soft but heavy placement rather than a stomp. The torso rises slightly from compression and begins entering the repeating rhythm of the walk. A second limb begins to prepare for motion, establishing the cadence. The neck eases into the broader counterbalance pattern of the walk cycle. The tail remains behind the body rhythm, continuing to phase in gradually and preserving its long-chain delayed inertia.",
      "beat_return": "Seamlessly enter the first full phase of the sauropod walk loop. Torso position, limb timing, neck phase, tail inertia state, posture, lighting, and silhouette must align perfectly with the established walk cycle."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod, accurate Late Jurassic anatomy, enormous long-necked quadruped, columnar limbs, massively long neck and tail, barrel torso, realistic skin with wrinkled texture",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible — enormous inertia on every movement",
      "neck rise and turn is the primary alert signal",
      "everything happens at sauropod scale — massive and deliberate",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Sauropod in neutral idle. All four columnar limbs planted. Barrel torso centered. Neck forward in relaxed arc. Tail behind. Breathing visible.",
      "beat_2": "Alert triggers. The enormous neck begins a slow, powerful lift — the head rising visibly above its idle height as the neck straightens from its relaxed arc. The motion is deliberate and massive, each degree of rise clearly visible. Simultaneously, the neck begins a lateral turn toward an off-camera stimulus. Weight shifts rearward to support the rising neck mass — the hindlimbs compress visibly while the forelimbs lighten. The tail drifts opposite the head turn as counterbalance. Breathing tightens but remains visible.",
      "beat_3": "Full alert. The neck has risen and turned to a clearly elevated and oriented position — the head is now significantly higher and angled than idle. The animal surveys from its massive vantage point. A slow, deliberate blink occurs. The neck muscles are visibly taut under the enormous cantilevered mass. Weight is clearly biased rearward with the hindlimbs heavily loaded. The tail has reached its full counterbalance position, offset opposite the head orientation. Breathing is visible as controlled, deep cycles in the barrel torso.",
      "beat_4": "Holding alert posture. The head makes a distinct lateral adjustment from its elevated position — a visible re-orientation as if tracking movement. The enormous neck traverses a clear arc at its raised height. The weight shifts laterally as the head repositions, one set of limbs compressing more than the other. The tail performs a delayed corrective drift following the head repositioning. The barrel torso continues its breathing cycles throughout.",
      "beat_5": "Alert subsides. The neck begins its enormous descent — lowering slowly with clearly visible deceleration as gravity assists. The head simultaneously returns toward its forward orientation. The motion takes the full beat, each increment visible. Weight transfers forward as the neck mass lowers — the forelimbs compress as they receive the returning load. The tail descends from its counterbalance position. Breathing deepens. The massive system gradually returns to equilibrium.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Neck at resting arc, head forward, weight distributed, tail level."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart sauropod, accurate Late Jurassic anatomy, enormous long-necked quadruped, columnar limbs, massively long neck and tail, barrel torso, realistic skin with wrinkled texture",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible — enormous scale",
      "curiosity expressed through horizontal neck extension toward stimulus",
      "the neck is a reaching tool — it extends rather than just turns",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Sauropod in neutral idle. All four columnar limbs planted. Barrel torso centered. Neck in relaxed forward arc. Tail behind. Breathing visible.",
      "beat_2": "Curiosity initiates. The neck begins extending forward and laterally — not just turning, but visibly lengthening its reach toward an off-camera stimulus. The head drops slightly into a horizontal investigating angle. The enormous neck mass pulls the front of the body forward, loading the forelimbs with visible compression. The forelimb joints show increased flexion under the redistributed weight. The tail begins rising and drifting opposite as counterbalance. Breathing continues with visible barrel torso expansion.",
      "beat_3": "Full investigation reach. The neck is now clearly extended well beyond its idle length — the head has traveled a visible distance toward the stimulus at a horizontal investigating angle. A slow, heavy blink occurs. The neck creates an enormous cantilever, the base showing visible strain where it meets the shoulder. The forelimbs are at deep compression. The tail has risen to its full compensating height and offset. The barrel torso contracts on an exhale, the skin folds shifting visibly. The animal reads as a massive crane reaching toward something.",
      "beat_4": "Sustained interest. The head performs a slow, deliberate tilt at the end of its extended reach — examining the stimulus from a new angle. The neck holds its extension. A visible swaying motion develops in the neck, the enormous mass creating a natural pendular oscillation that reads clearly at projection scale. Weight holds forward. The tail makes a weighted adjustment. Breathing cycles continue visibly.",
      "beat_5": "Curiosity satisfied. The neck begins retracting — a slow, powerful withdrawal of the enormous mass back toward its resting arc. The head rises from its horizontal investigating angle. Weight transfers rearward off the forelimbs, which visibly extend as they unload. The tail descends from its elevated position with heavy delay. The neck settles back into its natural S-curve with a visible final oscillation. Breathing deepens. The whole system resolves toward equilibrium.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Neck at rest, head at idle height, weight distributed, tail level."
    }
  }
}
```

### Workflow files
(none in sheet)

## Gigantspinosaurus

### Walk Engineered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Jurassic stegosaur anatomy, quadrupedal herbivore with compact heavy body, realistic skin texture with osteoderms and keratinous plates, large rigid shoulder spikes",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso remains perfectly centered in frame as if camera is tracking",
      "no net forward translation (walk-in-place treadmill illusion)",
      "feet may slide subtly ONLY while planted to simulate ground movement",
      "short step length with slow, deliberate cadence",
      "heavy body mass with low center of gravity",
      "minimal vertical bounce, motion is grounded and weight-driven",
      "plates and shoulder spikes remain rigid with NO independent motion",
      "tail acts as steady counterbalance with subtle controlled sway",
      "no exaggerated sway, no floaty motion"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus begins in a neutral WALK-IN-PLACE stance on green screen. Torso centered in frame. Front left and rear right feet planted firmly beneath the body; front right and rear left slightly back. Body mass sits low between limbs. Head forward and level. Shoulder spikes are rigid and fixed. Plates stable. Tail extends straight back as a counterbalance. This is the exact reference pose the loop returns to.",
      "beat_2": "Weight shifts slowly onto the planted front left and rear right feet with a heavy, grounded transfer. Rear left foot lifts minimally and moves forward in a short step with very little vertical lift. Planted feet slide subtly backward beneath the torso. Skin compresses slightly under weight. The torso remains stable with almost no vertical displacement. Plates and shoulder spikes remain completely rigid.",
      "beat_3": "Rear left foot plants forward firmly. Front right foot lifts and steps forward in a short, controlled stride. The remaining planted feet continue a gentle backward slide. The body remains centered and low. Head shows slight inertial adjustment but remains steady. Tail makes a small stabilizing movement opposite the stepping limb.",
      "beat_4": "Weight transfers onto the newly planted rear left and front right feet. Rear right foot lifts and advances forward with a shallow arc. Planted feet continue subtle backward sliding. The body remains heavy and grounded with minimal vertical motion. Armor and spikes remain fully rigid, reading as a single integrated structure.",
      "beat_5": "Rear right foot plants forward. Front left foot begins to lift and step forward to restore the original stagger. The treadmill illusion continues via controlled backward foot sliding. Tail returns toward neutral alignment with slight inertial delay. Head and torso return to original posture.",
      "beat_return": "Return seamlessly – pixel for pixel – to the exact pose from Beat 1: identical torso position, foot placement, weight distribution, head angle, tail alignment, plate and spike positioning, lighting, and silhouette, forming a perfect loop."
    }
  }
}
```

### Walk Alt
(none in sheet)

### Idle Enginieered
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Late Jurassic anatomy, stegosaur family quadruped, massive paired shoulder spikes, smaller dorsal plates, heavy low-slung build, realistic skin texture with spike keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "shoulder spikes are rigid and prominent — they catch light as the body shifts",
      "dorsal plates remain rigid",
      "tail held level with continuous slow drift",
      "no exaggerated motion or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus in neutral idle on green screen. All four feet planted. Body mass low between the limbs. Massive shoulder spikes rise prominently from the shoulders. Smaller dorsal plates along the spine. Head forward, neck relaxed. Tail level. Breathing visible in the flanks.",
      "beat_2": "A deep breathing cycle begins. The flanks expand visibly outward, shifting the shoulder spikes — the massive paired spikes rock slightly outward as the ribcage swells beneath them, catching new angles of light. A lateral weight bias develops toward the right forelimb. The neck begins a slow deliberate drift to the left, the head tracking the movement. The tail starts a lazy rightward drift. Weight compression visible in the right shoulder.",
      "beat_3": "Breathing peaks. The shoulder spikes are at their widest displacement from the rib expansion. A clear blink occurs. The head reaches its leftward drift extent, making a visible stabilizing dip. The tail continues its rightward drift, out of phase with the head, creating overlapping motion. The weight bias holds on the right side. The dorsal plates catch shifting light as the spine adjusts under the lateral load.",
      "beat_4": "Exhale begins. The flanks contract and the shoulder spikes settle inward — a visible closing motion as the ribcage deflates. Weight transfers back through center and toward the left side. The neck reverses, beginning a slow rightward drift. The tail reverses direction with heavy delayed inertia. The dorsal plates shift in the light again. Every part of the body is in continuous overlapping motion.",
      "beat_5": "Exhale completes. The head settles toward center with a deliberate corrective tilt. Weight evens out across all four limbs with visible settling. The shoulder spikes return to their neutral angle. The tail decelerates its leftward drift. A new breath cycle begins in the flanks, keeping them in constant motion.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Idle alt
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Late Jurassic anatomy, stegosaur family quadruped, massive paired shoulder spikes, smaller dorsal plates, heavy low-slung build, realistic skin texture with spike keratin",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "shoulder spikes are the visual anchor — their motion from weight shifts is key",
      "dorsal plates remain rigid",
      "tail has independent continuous drift",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus in neutral idle. All four feet planted. Body low. Shoulder spikes prominent. Dorsal plates steady. Head forward. Tail level. Breathing visible.",
      "beat_2": "A lateral weight transfer develops through the torso. Weight shifts clearly to the left, compressing the left forelimb and hindlimb. The body tilts, causing the massive left shoulder spike to dip while the right spike rises — a visible seesaw motion that reads dramatically at projection scale. The neck begins a slow drift to the right, opposite the weight shift. The tail starts an independent leftward drift. Breathing expands the flanks with visible rib motion beneath the shoulder spikes.",
      "beat_3": "The leftward weight bias peaks. The shoulder spike seesaw is at maximum — the left spike noticeably lower, the right spike elevated and catching overhead light. A clear blink occurs. The head has drifted to its rightward extent. The tail continues its independent leftward path, out of phase with everything above. The breathing cycle peaks. The multiple overlapping motions create a clearly alive, breathing animal.",
      "beat_4": "Weight reverses direction, transferring rightward through center. The shoulder spikes begin their reverse seesaw — the right spike now descending as it takes load, the left rising. The neck begins drifting back leftward. The tail reverses with delayed inertia. The exhale contracts the flanks. The dorsal plates catch new lighting angles as the spine shifts with the weight transfer. Nothing is static.",
      "beat_5": "Weight approaches center and settles toward equilibrium. The shoulder spikes level out. The head returns toward forward-facing with a deliberate settling motion. The tail decelerates and returns toward its center line. Breathing continues — a new cycle already beginning. The body finds its balanced resting posture through overlapping settling motions.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop."
    }
  }
}
```

### Walk to Idle
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Jurassic stegosaur anatomy, quadrupedal herbivore with heavy compact body, rigid shoulder spikes and dorsal plates",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains perfectly centered in frame",
      "transition from walk-in-place into idle stance",
      "motion must show slow, minimal deceleration",
      "no abrupt halts or snapping",
      "shoulder spikes remain completely rigid",
      "plates remain stable with minimal settling",
      "tail movement extremely subtle and delayed",
      "feet transition from sliding to fully planted gradually"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus is in a steady walk-in-place cycle. Motion is slow and grounded. Torso stable. Plates and spikes rigid. Tail minimally stabilizing.",
      "beat_2": "Deceleration begins. Step length shortens slightly. The dragging motion becomes more controlled. The planted feet slide less. Overall rhythm slows gradually.",
      "beat_3": "Reduced motion phase. Steps become shorter and more deliberate. The body compresses slightly under weight during foot plant. Sliding continues but is diminishing.",
      "beat_4": "Final step. One foot plants firmly under the body. Remaining limbs adjust into a stable stance rather than completing full strides. Sliding motion stops completely. Tail continues a very slight delayed movement.",
      "beat_5": "Settling + breathing takeover combined. The body stabilizes and redistributes weight evenly across all limbs. The torso rises slightly from compression. Subtle breathing resumes. Plates and spikes remain rigid throughout.",
      "beat_return": "Match seamlessly into the first frame of the Gigantspinosaurus idle loop: identical stance, posture, plate alignment, spike orientation, lighting, and silhouette."
    }
  }
}
```

### Idle to walk
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Jurassic stegosaur anatomy, quadrupedal herbivore with compact heavy body, prominent rigid shoulder spikes, dorsal plates, realistic skin texture with keratin and osteoderms",
    "constraints": [
      "green screen background",
      "camera locked off",
      "torso remains perfectly centered in frame",
      "transition from idle stance into walk-in-place motion",
      "motion begins gradually with minimal visible intent",
      "no abrupt acceleration or snapping",
      "shoulder spikes remain completely rigid",
      "plates remain rigid with subtle inertial settling only",
      "tail movement extremely subtle and delayed",
      "feet transition from planted to low, dragging steps with gradual treadmill slide"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus stands in a neutral idle stance. All four feet planted. Body mass low and stable. Head forward and level. Shoulder spikes rigid. Plates aligned. Slow breathing visible.",
      "beat_2": "Intent phase begins. Breathing becomes slightly shallower. A subtle forward bias develops across the body. Weight shifts minimally across the limbs. Tail lags slightly behind with delayed inertia. No visible stepping yet.",
      "beat_3": "Commitment phase. Weight transfers onto a diagonal pair of limbs. The body compresses slightly under load. Opposite limbs begin to unload. Motion remains extremely subtle and grounded.",
      "beat_4": "First step begins. One limb lifts minimally and moves forward in a short, dragging motion. The planted feet begin a very subtle backward slide. Tail provides a slow stabilizing correction. Spikes and plates remain rigid.",
      "beat_5": "First step plants firmly. Weight redistributes. A slow, consistent walking rhythm begins forming. Sliding motion becomes consistent. The body remains low and stable with minimal vertical motion.",
      "beat_return": "Seamlessly enter the first full phase of the Gigantspinosaurus walk loop: identical torso position, foot timing, plate alignment, spike orientation, and motion rhythm."
    }
  }
}
```

### Reaction1
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Late Jurassic anatomy, stegosaur family quadruped, massive paired shoulder spikes as primary defensive feature, smaller dorsal plates, heavy low-slung build, realistic skin texture",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "defensive posture emphasizes the massive shoulder spikes",
      "weight shifts rearward toward tail weapon similar to stegosaurus",
      "dorsal plates remain rigid",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus in neutral idle. All four feet planted. Body low. Shoulder spikes prominent but at resting angle. Head forward. Tail level. Breathing visible.",
      "beat_2": "Defensive awareness triggers. The head turns noticeably toward an off-camera stimulus — a clear lateral rotation. Simultaneously, weight shifts visibly rearward, loading the hindlimbs. The front end lightens and the shoulders rise slightly, causing the massive paired shoulder spikes to become MORE prominent — they elevate and angle outward as the front of the body lifts, presenting them as a clear defensive display. The tail begins lifting from its resting position. Breathing quickens with visible flank motion.",
      "beat_3": "Full defensive display. The shoulder spikes are now at maximum presentation — elevated, angled outward, and catching dramatic light. They read as the primary defensive weapons, enormous and prominent. Weight is clearly loaded rearward with the hindlimbs compressed. The head holds its oriented position toward the threat, neck taut. The tail has risen to a ready angle behind. A heavy blink occurs. The dorsal plates catch new light angles from the shifted posture. The animal presents a wall of spikes and plates to the threat.",
      "beat_4": "Holding the display. The body makes a distinct lateral adjustment — shifting weight to one side, causing one shoulder spike to thrust even more prominently upward while the other maintains its presentation. The head makes a clear corrective turn, tracking the stimulus. The tail performs a weighted drift in its elevated position. Breathing is deep and forceful, each cycle visibly expanding the flanks beneath the spike bases. The display holds its intensity.",
      "beat_5": "Threat diminishes. The shoulders begin settling — the front end lowers as weight transfers forward, and the shoulder spikes gradually descend from their elevated display angle. The head eases back toward center. The tail lowers from its ready position. Hindlimbs extend as they unload. The shoulder spikes return toward their resting angle — still prominent, but no longer aggressively presented. Breathing slows and deepens.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Spikes at rest, head forward, weight centered, tail level."
    }
  }
}
```

### reaction2
```json
{
  "prompt": {
    "style": "photorealistic paleoart Gigantspinosaurus, accurate Late Jurassic anatomy, stegosaur family quadruped, massive paired shoulder spikes, smaller dorsal plates, heavy low-slung build, realistic skin texture",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso stays centered in frame",
      "no stepping or translation of the body through space",
      "all four feet remain planted at all times",
      "motion is slow but clearly visible and weight-driven",
      "curiosity expressed through gentle head extension similar to stegosaurus",
      "shoulder spikes shift as weight transfers forward",
      "no exaggerated animation or visible looping artifacts"
    ],
    "beats": {
      "beat_1": "Gigantspinosaurus in neutral idle. All four feet planted. Body low. Shoulder spikes at resting angle. Head forward. Tail level. Breathing visible.",
      "beat_2": "Curiosity initiates. The head lifts noticeably and begins a clear lateral turn toward an off-camera stimulus. The neck extends forward, visibly lengthening from its resting position. Weight shifts forward onto the forelimbs — the front shoulders compress and the shoulder spikes dip slightly from the forward loading, changing their lighting angle. The tail drifts opposite as counterbalance, rising slightly. Breathing continues with visible flank motion.",
      "beat_3": "Full investigation. The neck is clearly extended toward the stimulus, the head oriented and slightly tilted as if examining something. A distinct slow blink occurs. The forelimbs are visibly loaded — the shoulders compressed, the massive spikes at a lower angle from the forward weight bias. The tail has drifted to its full counterbalance position. The dorsal plates catch new light from the shifted posture. The animal is clearly leaning into its curiosity.",
      "beat_4": "Sustained interest. The head performs a deliberate secondary tilt — viewing from a new angle, similar to the stegosaurus curiosity pattern. The neck holds its extension. Weight remains forward. The shoulder spikes shift slightly as the body makes a lateral weight adjustment — one spike rises while the other maintains its angle, creating an asymmetric profile. The tail adjusts with delayed response. Breathing continues visibly.",
      "beat_5": "Interest fades. The head withdraws, the neck retracting back toward its resting length. Weight transfers rearward off the forelimbs — the shoulders rise and the spikes return to their prominent resting angle. The tail descends and drifts back toward center. The head tilt neutralizes. A final slow blink. Breathing deepens as the animal settles.",
      "beat_return": "Return seamlessly to the exact pose from Beat 1 forming a continuous loop. Head forward, neck at rest, spikes at resting angle, weight centered, tail level."
    }
  }
}
```

### Workflow files
(none in sheet)

