---
name: "photo_based_videos"
description: "Make a short video from a supplied photo while keeping the person's face, hijab and clothing unchanged."
---

# Photo-Based Videos

## Clarify the photo before you refuse

- Ask whether the photo is AI generated, the user's own photo or a photo the user has permission to use before you refuse a photo based video.

- Treat the user's answer as the provenance for that photo and keep it with the brief for the rest of the task.

- Do not generate a video from a photo of a real person when the provenance is still unclear.

## Pin the identity before you generate

- Ask for a clear reference photo of the face when the user reports drift or when no clear reference is in the conversation.

- Repeat the brief back in one line with duration, ratio, action and setting before you generate anything.

- State the identity to keep in the generation request in plain words, naming the face, hijab, clothing and any other feature the user named.

- Keep the same reference photo for every scene in a series unless the user supplies a new one.

## Generate and check the video before you deliver

- Generate the video once with `media.generate_video` using the confirmed brief and the pinned identity.

- Check the returned video for the requested duration and ratio before you deliver it.

- Compare the face, hijab and clothing in the returned video with the reference photo before you deliver it.

- Regenerate once with the reference restated when the face, hijab or clothing has changed, and tell the user plainly when the check still fails.

- Never deliver a drifted video as if it matches the reference, and never describe a video you did not receive.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a still image version when the motion version keeps changing the face.

- Ask the user to supply one clear front facing reference photo when the supplied photo is unclear.

- Offer a shorter clip or a single scene when a multi scene version keeps drifting.
