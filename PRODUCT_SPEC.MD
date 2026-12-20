Product Specification

1. Product overview

An open-source browser extension that helps users identify and filter AI-generated images on social media.

The product gives users control over their visual feed without requiring them to stop using AI tools or platforms.

2. Target audience

The product is designed for general internet users, including:

People who prefer human-created photography and artwork.
Artists and photographers.
People who want more transparency about online imagery.
Social media users who want control over their feeds.

No technical knowledge should be required to use the extension.

3. Initial platform

The first release will be a browser extension.

The initial development target is one supported social media website.

Other websites and mobile platforms may be considered later.

4. Initial scope

The first version will focus exclusively on images.

Out of scope for the initial version:

AI-generated videos.
AI-generated text.
Mobile applications.
Universal support for every social media platform.

5. Core functionality

Image identification

The extension should:

Detect images displayed on supported pages.
Check available provenance information, including C2PA credentials where supported.
Recognise supported AI-generated image markers where reliable.
Use an image classification model to estimate whether an image is AI-generated.
Explain the evidence behind its assessment.

Classification system

Every analysed image should receive one of three statuses:

Verified AI
Reliable provenance or other strong evidence identifies the image as AI-generated.

Likely AI
The detection model estimates that the image is AI-generated, but there is no conclusive provenance evidence.

Unknown
There is insufficient evidence to make a reliable assessment.

Missing metadata must never automatically mean that an image is human-created.

User controls

Users should be able to choose:

Show all images.
Show images with labels.
Blur likely AI-generated images.
Hide likely AI-generated images.
Use a stricter filtering setting.

The default experience should be cautious and avoid unnecessarily hiding human-created work.

6. User interface

The extension should have a simple, minimal interface.

It should include:

An enable/disable control.
Filtering preferences.
Detection status explanations.
A way to report incorrect results.
A simple settings page.

The interface should be understandable to non-technical users.

7. Privacy

Privacy is a core product requirement.

The extension should:

Process images locally wherever practical.
Avoid uploading browsing history.
Avoid collecting unnecessary personal information.
Require no account for basic functionality.
Explain clearly if any external service is ever introduced.

8. Technical direction

Proposed technologies:

WXT for browser extension development.
React and TypeScript for the interface.
ONNX Runtime Web for local machine-learning inference.
C2PA tools for provenance verification.
Python and PyTorch for model research and evaluation.

Technology choices may change as development progresses.

9. Accuracy and transparency

The product must not claim perfect AI detection.

Detection results should communicate uncertainty honestly.

Performance must be evaluated using diverse images, including:

Human-created photography.
Traditional digital artwork.
AI-generated images.
Human-created images edited using AI tools.
Mixed human and AI workflows.

False positives must be treated as an important product risk.

10. Initial success criteria

The first prototype should demonstrate:

Detection on one supported website.
At least one functioning filtering option.
Clear classification labels.
Basic privacy-preserving operation.
A working settings interface.

Accuracy targets will be established after testing on a representative dataset.

11. Future possibilities

Potential future development:

Additional browser support.
More social media integrations.
Improved detection models.
Community-supported detection research.
Optional mobile companion features.
More detailed image provenance information.

12. Product philosophy

People should decide what they see online.

The project supports transparency, human creativity, privacy and freedom of choice.
