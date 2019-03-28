

- Note that messge to be filtered with time synchronizer need have "Header" (time stamp). Those std_msgs (e.g std_msgs::Float32) don't have "Header". One may define custom msg. 

- Note that one should be careful with "::Ptr" and "::ConstPtr"