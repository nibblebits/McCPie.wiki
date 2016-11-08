Just like any JComponent McCPie can be added to a Panel or a JFrame.
This document will show you how to use the McCPie library.

Below is some simple code that demonstrates how the McCPie library can be used.
Please add it to your Java project and run the file.

> import com.mccarthydaniel.McCPie.McCPie;
> import com.mccarthydaniel.McCPie.Slice;
> import com.mccarthydaniel.McCPie.exceptions.NoColoursAvailableException;
> import javax.swing.JFrame;

> public class McCPieExample {
>     public static void main(String[] args) throws NoColoursAvailableException {
>         // Create a new instance of the McCPie chart.
>         McCPie chart = new McCPie();
>         // Set the title of the chart
>         chart.setTitle("Transport 2016");
>         
>         // Setup the pie slices
>         Slice walkers = new Slice();
>         walkers.setName("Walkers");
>         walkers.setValue(30);
>         walkers.setColour(chart.getRandomAvailableSolidColour());
>         
>         Slice cyclists = new Slice();
>         cyclists.setName("Cyclists");
>         cyclists.setValue(10);
>         cyclists.setColour(chart.getRandomAvailableSolidColour());
>         
>         Slice drivers = new Slice();
>         drivers.setName("Drivers");
>         drivers.setValue(100);
>         drivers.setColour(chart.getRandomAvailableSolidColour());
>         
>         Slice bus_users = new Slice();
>         bus_users.setName("Bus users");
>         bus_users.setValue(45);
>         bus_users.setColour(chart.getRandomAvailableSolidColour());
>         
>         // Add the slices to the pie chart
>         chart.addSlice(walkers);
>         chart.addSlice(cyclists);
>         chart.addSlice(drivers);
>         chart.addSlice(bus_users);
>         
>         // The pie chart is now ready to go so lets create a JFrame to add it to
>         JFrame frame = new JFrame();
>         frame.add(chart);
>         frame.setVisible(true);
>         frame.setSize(800, 500);
>         frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
>         
>     }
>     
> }

![Example output from the code above](http://i.imgur.com/aidNUwl.png)

If you followed this document correctly you should see something like the screenshot above.
