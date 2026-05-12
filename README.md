package com.identite.app

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class AIActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_ai)

        val input = findViewById<EditText>(R.id.inputText)
        val send = findViewById<Button>(R.id.sendBtn)
        val response = findViewById<TextView>(R.id.responseText)

        send.setOnClickListener {
            val msg = input.text.toString()

            val reply = when {
                msg.contains("vol") -> "Déclare ton vol au commissariat le plus proche."
                msg.contains("document") -> "Tu peux faire ta demande dans l’application."
                else -> "Je suis l’assistant d’Identité App."
            }

            response.text = reply
        }
    }
}
