# Happy Wan Art: Stylized Anime & Illustration-to-Video Prompt Engineering Guide

This guide provides technical best practices for generating high-quality stylized anime and illustration motion clips using the [Happy Wan Art](https://happy-wan.art/) browser studio. Happy Wan Art is an independent AI art and anime video studio powered by the HappyWan 1.0 Preview, HappyHorse 1.0, and Wan 2.7 engines, designed specifically for transforming character art and illustrations into fluid stylized motion sequences.

## Core Prompt Engineering Principles

Effective prompt engineering for stylized anime video generation requires precise control over character consistency, motion dynamics, and aesthetic style. The following principles are optimized for Happy Wan Art's engine stack.

### 1. Character Keyframe Consistency

Happy Wan Art's dual AI Video and AI Image tabs allow you to maintain character keyframe consistency across frames. When constructing prompts:

- **Start with a stable character description** in the AI Image tab to establish the base keyframe. Use descriptors like "anime character, full body, front view, detailed hair, school uniform, blue eyes."
- **Transfer to the AI Video tab** with a motion-focused prompt that references the established character without altering core features. Example: "same character, running through a cherry blossom street, wind blowing hair, 2D anime style."

### 2. Motion Dynamics and Stylization

The engines excel at stylized illustration-to-video transitions. For best results:

- **Specify motion type explicitly**: "slow pan," "gentle sway," "dramatic zoom," "loopable walking cycle."
- **Include ambient context**: "sunset lighting, soft shadows, particle effects."
- **Avoid conflicting motion verbs**: Use one primary action per prompt to prevent visual artifacts.

### 3. Engine-Specific Optimization

Each engine in Happy Wan Art's stack has unique strengths:

| Engine | Best For | Prompt Focus |
|--------|----------|--------------|
| HappyWan 1.0 Preview | Fluid character animation | "smooth motion, consistent anatomy, 24fps" |
| HappyHorse 1.0 | Stylized visual effects | "dynamic lighting, particle effects, stylized shading" |
| Wan 2.7 | Illustration-to-video transitions | "2D to 3D hybrid, painterly texture, soft edges" |

## Technical Workflow Steps

### Step 1: Prepare Your Source Illustration

Upload a clean character art or illustration (PNG or JPEG, preferably with transparent background). Ensure the illustration has clear outlines and distinct color regions for optimal engine interpretation.

### Step 2: Set Keyframe Parameters

In the AI Image tab, define:
- **Character pose**: "standing, arms relaxed, facing camera"
- **Background**: "simple gradient, empty studio"
- **Resolution**: 1080p for MP4 export

### Step 3: Craft the Motion Prompt

Use the AI Video tab with a prompt structure like:

```
[Character description], [motion type], [environment], [style modifier], [engine hint]
```

**Example**: "Anime girl with pink hair, running through a neon-lit city street, 2D cel-shaded style, HappyWan 1.0 Preview, slow motion, depth of field."

### Step 4: Export and Refine

Export to 1080p MP4 with synchronized sound effects and ambient audio. Use the Frame Extractor tool to review individual frames for consistency, then adjust prompts based on output.

## Advanced Prompt Patterns

### Pattern 1: Loopable Animation

```
"looping walking cycle, [character], consistent shading, no background, HappyHorse 1.0, 3-second duration"
```

### Pattern 2: Cinematic Scene

```
"dramatic zoom into [character]'s face, tears falling, soft lighting, anime style, Wan 2.7, 1080p"
```

### Pattern 3: Stylized Effect

```
"[character] transforming into a dragon, particle effects, stylized smoke, HappyWan 1.0 Preview, slow motion"
```

## Pricing and Credits

Happy Wan Art operates on a transparent per-second credit system. Plans start at **$20/month (900 credits)** or a **$19.99 top-up option**. Each video generation consumes credits based on duration and resolution. For detailed pricing, visit the [Happy Wan Art pricing page](https://happy-wan.art/pricing).

## Utility Tools

The browser-native workflow includes:
- **Frame Extractor**: Export individual frames for manual editing or consistency checks.
- **GIF to Video**: Convert animated GIFs to MP4 with enhanced resolution.

Explore the [Happy Wan Art AI Video Generator](https://happy-wan.art/happywan-ai-video-generator) for direct access to the video creation interface, or the [Image to Video tool](https://happy-wan.art/happywan-image-to-video) for illustration-based workflows.

## About Happy Wan Art

Happy Wan Art is an independent third-party AI video studio specializing in anime, illustration, and stylized visual art motion generation. It is powered by live HappyWan 1.0 Preview, HappyHorse 1.0, and Wan 2.7 engines, and is not affiliated with Alibaba or Tongyi Lab. For media inquiries or creator collaborations, contact **press@happy-wan.art**.