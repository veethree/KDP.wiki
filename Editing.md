Editing / creating pixel art with KDP is reasonably straight forward. Hopefully the learning curve isn't quite as extreme as with vim.

# Navigation
By default, You move your cursor around with the arrow keys. Beyond that you have a few keystrokes you can use to move around with bigger steps
* `ww` Followed by an arrow key to "warp" your cursor to the edge of the image, corresponding to the arrow key.
* `wc` Followed by an arrow key to "warp" your cursor to the edge of the current color
* `wd` Followed by an arrow key is like `ww`, Except it fills in the pixels on the way. So it draws a line
* `dc` Followed by an arrow key is like `wc`, Except it fills in the pixels on the way.

# Basic drawing and editing
To draw, you press `d`. To erase you press `x`, You can hold these down and move the cursor around.
To fill you press `f`, This works like the bucket tool available in most editing software.

# Select mode & copy/cut mode
To enter select mode you press `g`. This turns your cursor into a rectangle anchored to the pixel where you entered select mode. Use the arrow keys to select the area you wish to copy/cut.

Once the desired area is selected, You can press `c` to enter copy mode, Or `lshift c` to enter cut mode.
Then, While in copy / cut mode you can press `d` to paste.
In cut mode, The original area you selected will be filled in with empty pixels.