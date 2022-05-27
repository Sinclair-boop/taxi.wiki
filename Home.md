import 'package:flutter/material.dart';

void main() => runApp(MotoTaxi());

class MotoTaxi extends StatelessWidget {

  var info = "TAXI", apropos="a propos de l applidrdtttyfyuyuiyiyuytyfryt";
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'TAXI',
      theme: ThemeData(
        primarySwatch: Colors.deepPurple,
      ),
      home: Scaffold(
        appBar: AppBar(
          title: Text(info),
          centerTitle: true,
          ),
        body: Column(
          children: [
            Container(
              alignment: Alignment.center,
              padding: EdgeInsets.fromLTRB(50,50, 50,50),
              child: Text(
                apropos,
                style: TextStyle(fontSize: 35),
              ),
            )
          ],
        ),
        ),

      );
  }
}