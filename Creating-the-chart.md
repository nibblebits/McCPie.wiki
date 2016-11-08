Just like any JComponent McCPie can be added to a JPanel or a JFrame.
This document will show you how to use the McCPie library.

Please see the full example here: http://codejaw.com/ynpgq or here http://pastebin.com/kdivvU3v

If you follow the example pastes above you would of noticed how to get the McCPie working, if not let me further explain.

Here we create the McCPie instance and give it a title of "Transport 2016", This title was chosen
as this particular pie chart we are creating will be based on the imaginary survey the imaginary people have filled in on how they transport day to day.

    // Create a new instance of the McCPie chart.
    McCPie chart = new McCPie();
    // Set the title of the chart
    chart.setTitle("Transport 2016");

Here we are creating the slices of the pie chart for each individual type of transport we had on our imaginary survey.
The code is pretty straight forward we are creating a slice giving it a name, value and slice colour.
We have made the slice colour random and will be taken from a random list of available colours, this ensures our pie chart will look different every time and two slices of the pie chart will never look the same. If however you do want your own custom colours this is also possible.

        // Setup the pie slices
        Slice walkers = new Slice();
        walkers.setName("Walkers");
        walkers.setValue(30);
        walkers.setColour(chart.getRandomAvailableSolidColour());

        Slice cyclists = new Slice();
        cyclists.setName("Cyclists");
        cyclists.setValue(10);
        cyclists.setColour(chart.getRandomAvailableSolidColour());
        
        Slice drivers = new Slice();
        drivers.setName("Drivers");
        drivers.setValue(100);
        drivers.setColour(chart.getRandomAvailableSolidColour());
        
        Slice bus_users = new Slice();
        bus_users.setName("Bus users");
        bus_users.setValue(45);
        bus_users.setColour(chart.getRandomAvailableSolidColour());

Once we have created our slices for the pie chart we finally need to add them to the pie chart

        // Add the slices to the pie chart
        chart.addSlice(walkers);
        chart.addSlice(cyclists);
        chart.addSlice(drivers);
        chart.addSlice(bus_users);

All that needs to be done now is for the pie chart to be added to a JFrame or a JPanel.
So we now create a JFrame add the pie chart to it and set it visible.

       // The pie chart is now ready to go so lets create a JFrame to add it to
        JFrame frame = new JFrame();
        frame.add(chart);
        frame.setVisible(true);
        frame.setSize(800, 500);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

You can see example output below for how the chart may look upon completion of this document:

![Example output from the code above](http://i.imgur.com/aidNUwl.png)

If you followed this document correctly you should see something like the screenshot above.
Also remember if you are using a decent IDE such as Netbeans you can use the GUI editor and import McCPie into the pallet provided allowing you to use a nice GUI editor with McCPie. But do note the code above to create the slices would still need to be present.
