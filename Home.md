# Ideas/notes:

Visibility with conic constraints:

## States
- With the following program:

![program](https://user-images.githubusercontent.com/24191597/159267494-85f60ad6-73a8-4bae-bb06-7d9081a2fedf.png)

we got the visibilities and distances (in both plots colors (blue, orange, green) correspond to (mixing, optimized, conic) programs (in this example, we have depolarising noise with noise parameter = 0.99):

![visibilities_states_0 99](https://user-images.githubusercontent.com/24191597/160112849-c135fa1a-9718-4789-838b-6f661bf10bd9.png)
![distances_states_0 99](https://user-images.githubusercontent.com/24191597/160112845-dfeac9bf-d786-421a-bfdd-d7d6e4e0923d.png)


## Unital channels
- With the following program:

![program](https://user-images.githubusercontent.com/24191597/160113202-a40e6ee0-00c6-4e06-ac92-3e3a903278fc.png)


we got the visibilities and distances (in both plots colors (blue, orange, green) correspond to (mixing, optimized, conic) programs (in this example, we have depolarising noise with noise parameter = 0.99):

![visibilities_channels_0 99](https://user-images.githubusercontent.com/24191597/160112819-70e9e14e-2deb-4381-9c51-3e5c96724a11.png)
![distances_channels_0 99](https://user-images.githubusercontent.com/24191597/160112817-cb563b27-9b87-43af-bf4c-a1828bede290.png)


## Non-unital channels
- With the following program:

![program](https://user-images.githubusercontent.com/24191597/160368650-1ae35f1b-333f-443c-bb28-c5d6b3a6f64d.png)

we got the visibilities and distances (in both plots colors (blue, orange, green) correspond to (mixing, optimized, conic) programs (in this example, we have amplitude damping noise with noise parameter = 0.99):


![visibilities](https://user-images.githubusercontent.com/24191597/160370940-40aad395-cfb0-473d-9062-dc1013cc7cbd.png)
![distances](https://user-images.githubusercontent.com/24191597/160370954-735d48ab-7731-4d24-a12f-60127376ad2c.png)

## Comments
Visibilities are generally higher for *optimized* and *conic* programs, but that does not translate to groundbreaking improvements in terms of distances.
For larger depths they usually stabilize at similar levels.
Good thing to note is that we are still way better than brute-force (not shown on plots).