# Cinematic Camera
Note: hold down `F5` during simulation to enable the cinematic camera.
## Contents
- [Commands](#commands)

## Commands
- ### `cin_add`
  Usage: `cin_add <?duration: float> <?ease: bool> <?index: int>`
  
  [`Optional`] duration (float): how long to move from the previous frame to this keyframe
  
  [`Optional`] ease (bool): whether to ease the camera (might do nothing idk)
  
  [`Optional`] index (int): index to insert the keyframe 
- ### `cin_delete`
  Usage: `cin_delete <?index: int>`
  
  [`Optional`] index (int): index of the keyframe to delete [`Default: 0`]

- ## `cin_modify`
  Usage: `cin_modify <index: int> <?duration: float> <?ease: bool>`
  
  [`Required`] index (int): index of the keyframe to modify

  [`Optional`] duration (float): how long to move from the previous frame to this keyframe
  
  [`Optional`] ease (bool): whether to ease the camera (might do nothing idk)
  
- ## `cin_restore`
  Usage: `cin_restore <index: int>`
  
  [`Required`] index (int): index of the keyframe which the camera position will restore to

- ## `cin_list`
  Usage: `cin_list`
  
  Lists the current keyframes

- ## `cin_duration`
  Usage: `cin_duration <?duration: int>`

  [`Optional`] duration (float): set the total duration (when in one_duration mode)

- ## `cin_mode`
  Usage: `cin_mode`
  
  Toggles the cinematic camera mode between `ONE_DURATION` and `MULTI_DURATION`