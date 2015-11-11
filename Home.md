Welcome to the mystudio wiki!

<pre>
   '_id' => '',
                'name' => 'required;string 5,128',
                'description' => 'required;string',
                'creator' => 'mongoIdStr',
                'circle' => 'mongoIdStr',
                'items' => array (
                        '*' => array (
                                'item' => 'required;mongoIdStr',
                                'period' => 'required;string 1' 
                        ) 
                ),
                'for' => array (
                        '*' => 'mongoIdStr;ref CircleTree _id' 
                ),
                'auditor' => array (
                        '*' => 'mongoIdStr;ref CircleTree _id' 
                ),
                'count_pick' => 'int',
                'status' => 'int',
                'update_time' => 'timestamp',
                'create_time' => 'timestamp' 
</pre>