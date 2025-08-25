# Part-4-code
//
//  ViewController.swift
//  IntroduceStudent
//
//  Created by Monique Villadiego on 8/24/25.
//

import UIKit

class ViewController: UIViewController {

    @IBOutlet weak var morePetsSwitch: UISwitch!
    @IBOutlet weak var morePetsStepper: UIStepper!
    @IBOutlet weak var firstNameTextField: UITextField!
    @IBOutlet weak var lastNameTextField: UITextField!
    @IBOutlet weak var schoolNameTextField: UITextField!
    
    @IBOutlet weak var yearSegmentedControl: UISegmentedControl!
    
    @IBOutlet weak var numberOfPetsLabel: UILabel!
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    @IBAction func stepperDidChange(_ sender: UIStepper) {
        numberOfPetsLabel.text = "\(Int(sender.value))"
    }
    @IBAction func introduceSelfDidTapped(_ sender: UIButton) {
        let year = yearSegmentedControl.titleForSegment(at: yearSegmentedControl.selectedSegmentIndex) ?? "Unknown"

            let first = firstNameTextField.text?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
            let last  = lastNameTextField.text?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
            let school = schoolNameTextField.text?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
            let pets = numberOfPetsLabel.text ?? "0"
            let wantsMore = morePetsSwitch.isOn ? "true" : "false"

            let introduction = """
            My name is \(first) \(last) and I attend \(school).
            I am currently in my \(year) year and I own \(pets) dogs.
            It is \(wantsMore) that I want more pets.
            """

            print(introduction)

            let alert = UIAlertController(title: "My Introduction", message: introduction, preferredStyle: .alert)
            alert.addAction(UIAlertAction(title: "Nice to meet you!", style: .default))
            present(alert, animated: true)
    }
    

}
