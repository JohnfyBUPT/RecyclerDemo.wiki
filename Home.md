
***
Welcome to the RecyclerDemo wiki!
#A Simple Android RecyclerView demo
***
## Features 1 : Event passing from adapter to activity
One way is to send otto messages,but a wiser way and the way I used here is to implement a interface declared in the adapter,then pass the activity handle to the adapter instance,then,when events are triggered,call the interface's method,which will call the implemented method in the activity next.
### interface in the adapter
    public static interface RecyclerViewImp {
            void onItemClick(int position);
            boolean onItemLongClick(int position);
    }
### implement the interface
    public class RecyclerActivity extends Activity implements PersonAdapter.RecyclerViewImp
### Pass the activity into the adapter
    adapter = new PersonAdapter(personList);
    adapter.setOnRecyclerViewListener(this);
### When event is triggered
    @Override
        public void onClick(View v) {
            if (null != recyclerViewImp) {
                recyclerViewImp.onItemClick(this.getPosition());
            }
        }
    @Override
        public boolean onLongClick(View v) {
            if (null != recyclerViewImp) {
                return recyclerViewImp.onItemLongClick(this.getPosition());
            }
            return false;
        }