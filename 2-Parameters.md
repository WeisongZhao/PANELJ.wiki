## Instructions

- Block size: keep the default value.
- Pixel size: input your pixel size;

There are only two parameters should be adjusted according to your data and specific usage.

-Background intensity (8bit scale, 0~255): This parameter should be selected to remove background area calculation but avoiding to overfilter the image content.
- Skip: We can skip `2~4` pixels for each rolling operation to accelerate the mapping calculation `4~16` times.


## Examples
![sl4-5](https://user-images.githubusercontent.com/38429821/191058760-f33930cd-e32a-4dc3-874c-e8e66ad54ae7.png)

See also [PANELM Wiki](https://github.com/WeisongZhao/PANELM/wiki) for more details!