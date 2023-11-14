## Multiple view controllers<br>
1. Go to Editor, Embed in, Select Navigation Controller<br>
2. Add view Controller from +(UI Component library)<br>
3. For Action Segue: Drag & Drop a connection from a button to new view Controller, SELECT **Show**<br>
4. Name the connection between view Controllers, select the connection and name as **ResultSegue** in identifier.<br>
5. Add labels to display results in NEW ResultViewController, For String interpolation<br>
6. Select on project file, Add **New File(Cocoa Touch Class)**. Should be subclass of UI Controller, Change Class to **ResultViewController**.<br>
7. The ResultViewController file should be below **info. File.**<br>
8. In Attribute Inspector of ResultVewController, Add class Name as **ResultVewController**, Check Inherit Module from target.<br>
9. **Run** the Project for Once.
10. For ResultSegue to work, we have to add a **prepare func** in viewController.
11. override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        var transition = segue.identifier
        
        if transition == "resultSegue"{
            var destination = segue .destination as! ResultViewController
            
            destination.amount = amountOutlet.text!
            destination.discRate = discountRateOutlet.text!
            destination.result = String (priceAfterDiscount)
            
            amountOutlet.text = ""
            discountRateOutlet.text = ""
            
        }
    }

## Animations
func updateAndAnimate(_ imageName : String){
        
        //making the current image opaque.
        UIView.animate(withDuration: 1, animations: {
            self.imageOutlet.alpha = 0
        })
        
        //Assign the new image with animation and make it transparent. (alpha = 1)
        
        UIView.animate(withDuration: 1, delay:0.5, animations: {
            self.imageOutlet.alpha = 1
            self.imageOutlet.image = UIImage(named: imageName)
        })
        

    }


