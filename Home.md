Welcome to the ActivityRecyclerView1 wiki!
  Intent intent = getIntent();
        String nm = intent.getExtras().getString("name");
        String ag = intent.getStringExtra("age");
        Log.e("practice","intent"+nm);
        Log.e("practice","intent"+ag);