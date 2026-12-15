# VDS patches for skip-fuse-ui

## Port to upstream 1.21.0 (branch vds/1.21.0)

Base: vds/1.19.4 (tag 1.19.4-vds.1, plus 999f733 haptic merge) merged with upstream tag 1.21.0.

Carried patches (all still needed; none covered upstream):
- 33f0333 Bridge the location-aware context menu action (ContextMenu.swift).
- c52c468 Preserve haptic impact weight, flexibility and intensity (SensoryFeedback.swift; needs SkipUI HapticFeedbackImpact from the skip-ui fork).
- d6a5ad8 Resolve redundant Swift 6.4 diagnostics (GroupBox, Image, Gesture, SkipUI.swift, AdditionalViewModifiers, EnvironmentValues).
- f2a7425 Retain Java-backed views across JNI call frames (AnimationLifetimeReferenceTests).
- b9b8237 Preserve observed Swift types across erased change callbacks.
- PR #1 be2a880 Bridge DragGesture.Value.isCancelled from SkipUI.DragGestureValue (requires skip-ui fork 3f2a4278).

Dropped:
- d20ed91 Initialize empty accessibility option sets without recursion: upstream PR #132 (b2496aa, "a11y-traits-recursive-init") makes the same fix (`self.init(rawValue: 0)`). Conflict in Accessibility.swift resolved to upstream; our AccessibilityOptionSetTests still pass.

Conflicts: Accessibility.swift only (above).

Minimum siblings (upstream 1.21.0 Package.swift): skip 1.9.8, skip-fuse 1.0.3, skip-bridge 0.17.3, skip-android-bridge 0.6.6, swift-jni 0.5.0, skip-ui 1.68.0. No direct skip-model/skip-foundation dependency (transitive via skip-ui). VDS additionally needs the skip-ui fork (HapticFeedbackImpact; DragGestureValue.isCancelled).
