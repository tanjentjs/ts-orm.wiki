* All foreign key relationships are just special fields on data contracts of the type foreignKeyType<T extends DataContract> with a slightly different decorator
* These fields have two methods
   * fetch()
     * Returns a promise to the related object(s)
   * set(obj: T)
     * Returns a promise to update the record
* All of the foreign key objects have a static fetch method for reverse lookups when the other side of the relationship doesn't reciprocate the relationship
* All relationships use join tables to simplify object -> database table reconciliation
  * These tables may not be created until an object with the relationship is acted upon
* The following relationship types are supported
   * OneToOne
   * OneToMany (Represents the one side of the relationship, returning an array)
   * ManyToOne (Represents the many side of the relationship, returning one object)
   * ManyToMany

Example
-------
Starting with two data contracts
```ts
    import {DataContract, field} from 'tanjentjs-ts-orm/node';

    export class ContractOne extends DataContract {
    	@field()
    	public data: string;
    }

    export class ContractTwo extends DataContract {
    	@field()
    	public data: string;
    }
```
Import the required relationship from the node library and add the field
```ts
    import {DataContract, field} from 'tanjentjs-ts-orm/node';
    import {OneToOne, relatedField} from 'tanjentjs-ts-orm/node/relationships';

    export class ContractOne extends DataContract {
    	@field()
    	public data: string;
    	@relatedField(ContractTwo)
    	public ContractTwo: OneToOne<ContractTwo>;
    }

    export class ContractTwo extends DataContract {
    	@field()
    	public data: string;
    	@relatedField(ContractOne)
    	public OtherContract: OneToOne<ContractOne>;
    }
```