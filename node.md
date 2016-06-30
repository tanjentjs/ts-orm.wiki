1. In your index file add the following
    ```ts
    import {connect} from 'tanjentjs-ts-orm/node';

    connect('database', 'username', 'password')
    ```
    Note: You can also add a fourth paramter of type [sequelize.Options](http://docs.sequelizejs.com/en/latest/api/sequelize/)
2. Create your object file
    ```ts
    import {DataContract, DataConnection, register, field} from 'tanjentjs-ts-orm/node';
    import { Injectable } from '@angular/core';
    
    export class UserContract extends DataContract {
    	@field()
    	public username: string;
    }
    
    @Injectable()
    @register('core')
    export class User extends DataConnection<UserContract> {
    	protected getContract() {
    		return UserContract;
    	}
    }
    ```
    Note: The @register and @Injectable lines are only necessary if using the api layer
3. Use the DataConnection object, it should have methods which return promises to your
    DataContract object