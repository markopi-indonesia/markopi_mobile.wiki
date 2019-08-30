1. Jika ingin fetching data dari firestore dan menampilkan dalam bentuk listview ataupun gridview , dapat menggunakan contoh berikut:
```StreamBuilder<QuerySnapshot>(
          stream: Firestore.instance.collection('menu').snapshots(),
          builder: (BuildContext context, AsyncSnapshot<QuerySnapshot> snapshot) {
            if (!snapshot.hasData) return CircularProgressIndicator();

            List<Menu> listMenu = [];

            snapshot.data.documents
                .forEach((data) => listMenu.add(Menu.fromSnapshot(data)));

            if (listMenu.isEmpty) {
              print('menu is empty');
            }

            return GridView.builder()
```

2. 