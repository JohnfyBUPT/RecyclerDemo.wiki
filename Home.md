Welcome to the RecyclerDemo wiki!
#A Simple Android RecyclerView demo
***
## Features 1 : Event passing from adapter to activity
One way is to send otto messages,but a wiser way and the way I used here is to implement a interface declared in the adapter,then pass the activity handle to the adapter instance,then,when events are triggered,call the interface's method,which will call the implemented method in the activity next.
### Interface in the adapter
#+BEGIN_SRC java
public static interface RecyclerViewImp {
        void onItemClick(int position);

        boolean onItemLongClick(int position);
}
#+END_SRC