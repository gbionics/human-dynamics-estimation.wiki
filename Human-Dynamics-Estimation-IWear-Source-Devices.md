Documentation for running the wearable data source can be found in [`wearables`](https://github.com/robotology/wearables) at the following links:
- [FTShoes](https://github.com/robotology/wearables/blob/master/doc/How-to-run-FTshoes.md)
- [XsensSuit](https://github.com/robotology/wearables/blob/master/doc/How-to-run-XsensSuit.md)
- [iCub robot](https://github.com/robotology/wearables/blob/master/doc/How-to-run-iCub-as-wearable-source.md)


Accordingly the the desired application, a certain number of wearable source is required accordingly to the following table:

| Application | hardware | werable device | 
|:----------:|:----------:|:----------:| 
| Inverse Kinematics | kinematic sensors | XsensSuit |
| Dynamics Estimation | kinematic sensors <br> FTshoes | XsensSuit <br> FTshoes |
| Human-Robot Interaction | kinematic sensors <br> FTsensors <br> FTshoes | XsensSuit <br> FTshoes <br> robot |
| Whole-Body Retargeting | kinematic sensors <br> robot | XsensSuit |