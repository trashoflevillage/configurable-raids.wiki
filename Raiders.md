A **raider** is an object that represents an individual raider. The parameters are as follows;
| Key      | Value      | Default Value      |
| ------------- | ------------- | ------------- |
| type | The ID of the hostile entity to use. | Required |
| chance | Any number between 0 and 1 representing the percent chance of this mob appearing. (Inclusive) | 1.0 |
| passenger | A raider that will ride this raider. | None |
| difficulty | The minimum difficulty that this raider will spawn on. (EASY, NORMAL, HARD) | "EASY" |
| amount | The amount of times the game will attempt to spawn a raider using this object. | 1 |